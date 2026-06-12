# Research: sources/gcc/gcc/config/linux-android.h

## Purpose
This header layers Android-specific policy onto Linux-family targets. It determines when Android identity macros are exposed and defines the Android side of compile, link, library, and crt-selection specs.

## Important APIs/Data Structures
Key macros are `ANDROID_TARGET_OS_CPP_BUILTINS`, `LINUX_OR_ANDROID_CC`, `LINUX_OR_ANDROID_LD`, `ANDROID_LINK_SPEC`, `ANDROID_CC1_SPEC`, `ANDROID_CC1PLUS_SPEC`, `ANDROID_LIB_SPEC`, `ANDROID_STARTFILE_SPEC`, and `ANDROID_ENDFILE_SPEC`. The `NOANDROID` macro abstracts whether Android is the default target or an opt-in/opt-out mode.

## Control Flow
Spec flow is the core logic. Preprocessing defines `__ANDROID__` only when `TARGET_ANDROID` is active, and later GCC chooses Linux or Android compiler/linker specs using the `LINUX_OR_ANDROID_*` selector macros. Android mode also injects Bionic/PIC defaults, disables exceptions/RTTI by default for C++, and changes crt object selection.

## Dependencies
The file depends on a parent Linux config layer that defines `TARGET_ANDROID`, option semantics such as `-mandroid`, and spec composition sites that call the chooser macros. It also assumes Android crt object naming conventions and Bionic runtime behavior.

## Integration Points
It integrates with the driver front end, preprocessor builtins, and target linker/startfile selection. This is the policy layer that lets one Linux-family target switch between generic GNU/Linux and Android userland conventions.

## Risks
Spec strings are brittle here because Android behavior depends on default-versus-explicit option state. Miswiring `NOANDROID`, PIC defaults, or crt names can yield incorrect link lines or ABI-incompatible binaries even when compilation itself succeeds.

## Test/Build Signals
Important signals are driver tests around `-mandroid` and `-mno-android`, preprocessor checks for `__ANDROID__`, and link-line inspections showing Android crt objects, `-ldl`, `-Bsymbolic` for shared libraries, and the expected C++ default flags in Android mode.
