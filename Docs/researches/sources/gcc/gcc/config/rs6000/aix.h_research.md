# Research: sources/gcc/gcc/config/rs6000/aix.h

## Purpose
This header provides the base AIX target definition layer for the RS/6000 backend. It establishes the AIX ABI, stack and TOC rules, linker/loader specs, builtin preprocessor environment, record-layout quirks, and several AIX-specific driver and collect2 behaviors.

## Important APIs/Data Structures
- ABI selectors: `DEFAULT_ABI`, `TARGET_AIX`, `TARGET_AIX_OS`, `TARGET_HAS_TOC`, `FIXED_R2`, and `FIXED_R13`.
- Frame and stack macros: `STACK_BOUNDARY`, `RS6000_STARTING_FRAME_OFFSET`, and `STACK_DYNAMIC_OFFSET`.
- Collect/link integration: `COLLECT_EXPORT_LIST`, `COLLECT_SHARED_INIT_FUNC`, `COLLECT_SHARED_FINI_FUNC`, `REAL_NM_FILE_NAME`, `LINK_SPEC`, `LIB_SPEC`, `LINK_SYSCALLS_SPEC`, and `LINK_LIBG_SPEC`.
- Preprocessor setup: `TARGET_OS_AIX_CPP_BUILTINS()` publishes `_AIX`, `_POWER`, `__PPC__`, `__powerpc__`, and 64-bit variants based on `TARGET_64BIT`.
- Layout and calling tweaks: `ADJUST_FIELD_ALIGN`, `ROUND_TYPE_ALIGN`, `AGGREGATE_PADDING_FIXED`, `AGGREGATES_PAD_UPWARD_ALWAYS`, and `BLOCK_REG_PADDING`.
- Driver self-specs and target hooks: `TARGET_PRECOMPUTE_TLS_P`, `ASM_OUTPUT_DWARF_TABLE_REF`, and `SUBTARGET_DRIVER_SELF_SPECS`.

## Control Flow
The header is declarative overall, but several macros branch on target state. `TARGET_OS_AIX_CPP_BUILTINS()` emits different CPU assertions for 32-bit and 64-bit builds. Frame-offset macros consult `cfun` and `crtl` to account for `alloca` and outgoing argument size. Layout macros defer to helper routines when AIX's nonstandard alignment mode is active. The linker specs also branch on `shared`, `static`, `g`, and profiling options.

## Dependencies
- Core RS/6000 backend state such as `TARGET_64BIT`, `TARGET_ALIGN_NATURAL`, `flag_pic`, `cfun`, and `crtl`.
- AIX-specific helpers like `rs6000_aix_asm_output_dwarf_table_ref`, `rs6000_special_adjust_field_align`, `rs6000_special_round_type_align`, and `rs6000_aix_precompute_tls_p`.
- collect2 conventions for scanning shared-library init/fini symbols.
- External AIX tools and paths such as `/usr/ucb/nm`, `%R/lib/syscalls.exp`, and `%R/usr/lib/libg.exp`.

## Integration Points
This header is the base layer used by the AIX version-specific headers and by the RS/6000 backend proper. It shapes driver behavior, assembler and linker invocation, record layout, TLS lowering, exception metadata, and collect2's library-constructor handling.

## Risks
- The file encodes many AIX ABI quirks in macros, so a change can alter layout, link semantics, and preprocessor behavior simultaneously.
- Hardcoded external tool paths and binder flags make the configuration sensitive to host packaging differences.
- The collect2 workaround for AIX constructor ordering is subtle; changing exported symbol names or scanning rules can break C++ initialization across DSOs.
- TOC, padding, and alignment settings are ABI-significant and can break interoperability with system libraries if changed incorrectly.

## Test/Build Signals
Good signals are successful GCC bootstrap/configure for AIX, correct 32/64-bit predefined macros, correct binder flags in driver output, working constructor/destructor ordering in shared libraries, and stable struct layout and exception handling in AIX target tests.
