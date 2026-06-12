# Research: sources/gcc/gcc/config/i386/lynx.h

## Purpose
This header customizes the i386 target for LynxOS. It defines OS predefines, forces System V style structure return, adjusts aligned BSS output, remaps debugger registers for the Lynx GDB convention, and disables automatic TLS support assumptions.

## Important APIs/Data Structures
The important interfaces are `TARGET_OS_CPP_BUILTINS`, `DEFAULT_PCC_STRUCT_RETURN`, `ASM_OUTPUT_ALIGNED_BSS`, `DEBUGGER_REGNO`, `SUBTARGET_EXTRA_SPECS`, `ASM_OUTPUT_ALIGN`, and `HAVE_AS_TLS`. `DEBUGGER_REGNO` is the most intricate item because it hard-codes a custom mapping for general and x87 stack registers.

## Control Flow
Compile-time macro expansion drives all behavior. GCC emits different predefined macros, chooses the Lynx debugger numbering path, and avoids enabling TLS support simply because gas was detected during configure.

## Dependencies
It depends on the generic i386 backend, `asm_output_aligned_bss`, debugger register arrays for 64-bit mode, and register-number constants such as `FIRST_STACK_REG` and `LAST_STACK_REG`. It also interacts with broader Lynx configuration in `config/lynx.h`.

## Integration Points
This header layers OS-specific behavior onto the common i386 configuration. The debugger register remap is especially important for integration with Lynx-targeted debugging tools and debug-info consumers.

## Risks
Manual register remapping is brittle and easy to desynchronize from actual debugger expectations. Undefining `HAVE_AS_TLS` also changes backend feature assumptions in a non-obvious way, so TLS-related regressions may appear only on this target.

## Test/Build Signals
Useful signals include preprocessing checks for builtins, debug-info/register-number tests, and target assembly output tests for BSS alignment and no-TLS assumptions. Lynx-specific compile/link smoke tests are needed because this target diverges from the common GNU-user paths.
