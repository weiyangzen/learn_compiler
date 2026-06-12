# Research: sources/gcc/gcc/config/i386/darwin.h

## Purpose
Configures the x86 Darwin/Mach-O target. It sets ABI defaults, stack alignment requirements, PIC behavior, assembler/linker specs, Mach-O symbol and section handling, profiling, debugger register mappings, builtin initialization, and Darwin-specific sanitizer/runtime adjustments.

## Important APIs/Data Structures
- Core target macros such as `TARGET_MACHO`, `TARGET_OS_CPP_BUILTINS`, `CC1_SPEC`, `ASM_SPEC`
- Stack and ISA defaults: `MAIN_STACK_BOUNDARY`, `PREFERRED_STACK_BOUNDARY`, `TARGET_SUBTARGET*_ISA_DEFAULT`
- Mach-O hooks like `TARGET_MACHO_SYMBOL_STUBS`, `SUBTARGET_ENCODE_SECTION_INFO`, `ASM_MAYBE_OUTPUT_ENCODED_ADDR_RTX`
- Darwin-specific initialization hooks including `SUBTARGET_INIT_BUILTINS` and `REGISTER_SUBTARGET_PRAGMAS`

## Control Flow
The file is mostly declarative, but its macros steer many backend phases: option normalization, assembly emission, PIC handling, profiling emission, EH encoding, builtin registration, and sanitizer shadow setup. GCC's generic i386 and Darwin support code expands these hooks throughout compilation.

## Dependencies
Depends on generic Darwin target support (`darwin_*` helpers), Mach-O backend code, i386 option state, and generic assembly/debug infrastructure.

## Integration Points
This is the main bridge between GCC's i386 backend and Darwin/Mach-O conventions. The biarch Darwin headers layer on top of it by swapping `DARWIN_ARCH_SPEC` and related defaults.

## Risks
Darwin has strict stack-alignment and PIC conventions, so bad defaults can crash system libraries or break linking. Many macros are mode-sensitive between 32-bit and 64-bit, which raises regression risk across legacy and modern Darwin builds.

## Test/Build Signals
Strong signals include driver spec tests, Mach-O assembly and relocation checks, PIC/default-option tests, debug-register mapping tests, and compile tests verifying builtin initialization and pragma registration.
