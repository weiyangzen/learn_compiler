# Research: sources/gcc/gcc/config/pa/pa64-hpux.h

## Purpose
This overlay specializes the PA64 target for HP-UX. It supplies linker/library specs, startup file paths, assembler-mode splits for GNU vs HP tools, ELF/SUBSPA section directives, ctor/dtor/init-array handling, and HP-UX-specific weak/init/runtime constraints.

## Important APIs/Data Structures
- High-impact specs: `LINK_SPEC`, `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`.
- Toolchain/path macros: `MD_EXEC_PREFIX`, `STANDARD_STARTFILE_PREFIX_*`, `MD_STARTFILE_PREFIX*`.
- Assembler integration: `TARGET_GAS`, `TARGET_ASM_FILE_START`, `ASM_OUTPUT_ALIGNED_COMMON`, `ASM_OUTPUT_EXTERNAL`, `ASM_OUTPUT_EXTERNAL_LIBCALL`, `ASM_DECLARE_FUNCTION_NAME`.
- Section controls for GAS and HP assembler paths: text/data/bss/init/fini/ctor/dtor array section op macros.
- Runtime policy macros: `SUPPORTS_INIT_PRIORITY`, `INIT_ENVIRONMENT`, `GTHREAD_USE_WEAK`, `TARGET_ATTRIBUTE_WEAK`.

## Control Flow
- The first branch selects GNU ld vs HP ld defaults, producing different `LINK_SPEC` and `LIB_SPEC` strings.
- A second major branch selects GNU assembler (`USING_ELFOS_H`) vs HP assembler, changing file-start hooks, section directives, external symbol typing, and label formatting.
- Startup and teardown object selection varies by HP-UX release (`TARGET_HPUX_11_31`, `TARGET_HPUX_11_11`, fallback).
- The overlay explicitly disables init/fini-call style startup and instead relies on array initializers and custom start/end file selection.

## Dependencies
- Builds on `pa.h` and PA64 register/runtime assumptions.
- Depends on HP-UX runtime library layout, HP/GNU linker behaviors, and helpers like `pa_hpux64_gas_file_start`, `pa_hpux64_hpas_file_start`, `pa_hpux_asm_output_external`, and `pa_encode_label`.
- Interacts with collect2, crt objects, libgcc stubs, and milli libraries.

## Integration Points
- Governs nearly all link-time behavior for PA64 HP-UX builds.
- Connects GCC asm output to either GNU ELF tools or HP assembler SUBSPA syntax.
- Controls how constructors/destructors and weak-symbol-related libgcc stubs are linked.

## Risks
- The file encodes many HP-UX toolchain quirks; wrong branch selection can break startup, weak references, or dynamic loading.
- Multiple comments note incompatibilities between GNU ld, HP ld, collect2, and HP-UX runtime semantics.
- Link/library specs are dense string programs and easy to regress invisibly.

## Test/Build Signals
- Full PA64 HP-UX bootstrap/link tests, especially shared/static/profiling variants, are the strongest signal.
- C++ ctor/dtor and `__cxa_finalize` coverage matters because `STARTFILE_SPEC`/`ENDFILE_SPEC` encode those requirements.
- GAS-vs-HP-assembler assembly tests and weak-symbol/static-link scenarios are high-value checks.
