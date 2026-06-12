# Research: sources/gcc/gcc/config/m68k/openbsd.h

## Purpose
`openbsd.h` is the OpenBSD-specific configuration overlay for m68k targets. It sets OpenBSD predefined macros, controls FPU-related CPP defines, adjusts type sizes and structure layout rules, selects aggregate-return policy, and disables unwind/named-section features that are not used by this non-ELF-oriented configuration.

## Important APIs/Data Structures
- OS predefined macros: `TARGET_OS_CPP_BUILTINS()` defines `__unix__` and `__OpenBSD__`, and asserts `system=unix` and `system=OpenBSD`.
- `CPP_SPEC` injects `__HAVE_68881__` and `__HAVE_FPU__` unless `-msoft-float` is used, and forwards `-posix`/`-pthread` to `_POSIX_SOURCE` and `_POSIX_THREADS`.
- `ASM_SPEC` passes CPU and PIC-related assembler switches.
- ABI/type overrides: `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`, and `WINT_TYPE`.
- Layout and calling-convention controls: `STRUCTURE_SIZE_BOUNDARY`, `PCC_STATIC_STRUCT_RETURN`, and `DEFAULT_PCC_STRUCT_RETURN`.
- Exception/object-format toggles: `DWARF2_UNWIND_INFO 0` and `TARGET_HAVE_NAMED_SECTIONS false`.

## Control Flow
- Preprocessing first establishes the OpenBSD personality and conditionally publishes hardware-FPU macros.
- The assembler-spec path reuses base CPU/PIC option forwarding rather than redefining the assembler protocol from scratch.
- ABI behavior is then changed through type and structure-alignment macros, including the decision to keep structure sizes multiples of 2 bytes.
- Aggregate return policy is split: `PCC_STATIC_STRUCT_RETURN` preserves a traditional convention, while `DEFAULT_PCC_STRUCT_RETURN 0` keeps GCC's default away from PCC-style struct return unless otherwise required.
- Unwind and named-section behavior are explicitly shut off for this configuration.

## Dependencies
- Depends on base m68k driver spec fragments such as `asm_cpu_spec` and the `FPIE*`/`FPIC*` spec macros defined through `m68k.h`.
- Assumes the frontend and runtime headers will interpret the predefined macros and type settings consistently with OpenBSD's `<machine/ansi.h>`.
- Interacts indirectly with `math-68881.h`-style inline usage by defining `__HAVE_68881__` and `__HAVE_FPU__` when hard float is enabled.

## Integration Points
- This header shapes user-visible preprocessing and ABI conventions for all m68k code compiled for OpenBSD.
- The FPU CPP defines are the connection point between backend option selection and libc/header behavior that may expose inline or hardware-FPU-specific paths.
- Disabling named sections and DWARF2 unwind info affects exception metadata, object layout, and debugger/runtime expectations.

## Risks
- The comment above `PCC_STATIC_STRUCT_RETURN` says the convention is traditional but "quite possibly wrong" and appears to disagree with gdb; that is an explicit warning about ABI/debugger tension.
- The header assumes non-ELF behavior strongly enough to disable unwind info and named sections, so reusing it in an ELF context would be unsafe.
- Publishing `__HAVE_68881__` based only on `-msoft-float` means user code may assume 68881 instruction availability whenever hard float is selected; that must stay aligned with actual backend targeting.
- Structure-size and return-policy choices are ABI sensitive and can silently break interoperability with objects built under different m68k/OpenBSD conventions.

## Test/Build Signals
- The comments tie several settings to system headers and debugger behavior, which identifies the main external compatibility surfaces.
- `CPP_SPEC` is a strong build signal because it directly changes preprocessed user code depending on FPU, POSIX, and pthread options.
- The explicit `DWARF2_UNWIND_INFO 0` and `TARGET_HAVE_NAMED_SECTIONS false` settings indicate that compile-only success is insufficient; object-format and debugging behavior also matter.
- No self-tests are present in the file, so validation depends on OpenBSD target regression runs and ABI/debugger compatibility checks.
