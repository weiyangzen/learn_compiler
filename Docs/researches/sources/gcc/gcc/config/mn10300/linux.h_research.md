# Research: sources/gcc/gcc/config/mn10300/linux.h

## Purpose

`linux.h` overlays the generic MN10300 target with Linux/GLIBC-specific policy. It changes predefined macros, linker and dynamic-loader behavior, the default processor, and assembly-label printing rules needed for the `am33_2.0-linux-gnu` configuration.

## Important APIs and Data Structures

This file is almost entirely macro API:

- `TARGET_OS_CPP_BUILTINS()` delegates to `GNU_USER_TARGET_OS_CPP_BUILTINS()`.
- `CPP_SPEC` injects Linux-oriented predefined macros such as `__AM33__`, `_POSIX_SOURCE`, `_REENTRANT`, and `_PTHREADS`.
- `GLIBC_DYNAMIC_LINKER` and `LINK_SPEC` select the ELF dynamic linker and `shared`/`static` link behavior.
- `PROCESSOR_DEFAULT` changes the default CPU to `PROCESSOR_AM33_2`.
- `PRINT_OPERAND`, `PRINT_OPERAND_ADDRESS`, and `ASM_OUTPUT_LABELREF` wrap the generic MN10300 printers with `mn10300_protect_label`.

The only explicit data declaration is:

- `extern int mn10300_protect_label;`

That flag is shared with `mn10300.cc` and tells the Linux port when symbol references must be prefixed with `+` to disambiguate them from register names.

## Control Flow

The control flow is preprocessor- and emission-driven:

1. Front-end preprocessing consults `CPP_SPEC` to emit Linux-appropriate predefined macros.
2. Driver/link logic uses `LINK_SPEC` and `GLIBC_DYNAMIC_LINKER` to configure ELF shared or static linking.
3. During final assembly emission, Linux-specific `PRINT_OPERAND` and `PRINT_OPERAND_ADDRESS` wrappers temporarily set `mn10300_protect_label`.
4. `ASM_OUTPUT_LABELREF` checks that flag and conditionally prefixes `+` before symbol names, preventing ambiguous assembly syntax in contexts where symbol names would otherwise look like register tokens.

## Dependencies

- Depends on generic GNU/Linux driver macros such as `GNU_USER_TARGET_OS_CPP_BUILTINS()` and `GNU_USER_DYNAMIC_LINKER`.
- Depends on the base MN10300 printers implemented in `mn10300.cc`.
- Depends on `mn10300_protect_label` state shared with the main backend implementation.

## Integration Points

- Extends `mn10300.h` rather than replacing it; the Linux port keeps the underlying register, frame, and codegen model intact.
- Integrates directly with GCC driver specs and assembler output hooks.
- The `ASM_OUTPUT_LABELREF` override is the main syntax integration point with the target assembler.

## Risks

- The label-protection mechanism is stateful. If output wrappers fail to bracket operand printing correctly, symbol names can be emitted ambiguously or with unnecessary prefixes.
- Linux defaults the processor to `AM33_2`; code expecting baseline MN10300 defaults would silently target a different CPU.
- `CPP_SPEC` hardcodes architecture predefines, so mismatches with command-line CPU flags could leak into user-visible macros.

## Test/Build Signals

- Driver-spec tests should show the Linux dynamic linker path and shared/static switches from `LINK_SPEC`.
- Preprocessor tests are a direct signal for the `CPP_SPEC` behavior.
- Assembly-output tests that mention labels in operand/address contexts are the most direct validation of `mn10300_protect_label` handling.
- Because the file is small and override-oriented, build failures here usually indicate macro drift against GCC's driver or target hook expectations rather than deep codegen issues.
