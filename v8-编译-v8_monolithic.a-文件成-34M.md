参考文章 https://bugs.chromium.org/p/v8/issues/detail?id=9352

在 gn 文件中，编译配置文件
```
args.gn for macOS is

is_component_build = false
is_debug = false
target_cpu = "x64"
use_custom_libcxx = false
v8_monolithic = true
v8_use_external_startup_data = false
symbol_level = 0    
```
// symbol_level = 0  这个 options 是什么意思，不清楚，但是它是 v8_monolithic.a 变小的关键，不用这个 options 这个文件编译的就会变大。



其实感觉从这个步骤往下找，从 ninja -C out/x64.release，从 x64.release 这个步骤中编译 v8_monolithic.a 应该更好把。


https://v8.dev/docs/embed#run-the-example