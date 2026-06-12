# Research: sources/gcc/include/longlong.h

## Purpose
This header is a portability layer for mixed-size arithmetic primitives used when native C operators are insufficient or code generation needs architecture-tuned sequences. It supplies macro implementations for two-word multiply, divide, add, subtract, and bit-scan operations across many CPU families, with C fallbacks when no architecture-specific assembly path is available.

## Important APIs/data structures
- Required consumer-provided types and constants:
  - `UWtype`
  - `UHWtype`
  - `UDWtype`
  - `W_TYPE_SIZE`
  - related base integer typedefs such as `UQItype`, `USItype`, and `UDItype`
- Fundamental helper macros:
  - `__ll_B`
  - `__ll_lowpart`
  - `__ll_highpart`
- Arithmetic primitive macros:
  - `umul_ppmm`
  - `__umulsidi3`
  - `udiv_qrnnd`
  - `sdiv_qrnnd`
  - `add_ssaaaa`
  - `sub_ddmmss`
  - `smul_ppmm`
  - `count_leading_zeros`
  - `count_trailing_zeros`
- Tuning and capability macros:
  - `UMUL_TIME`
  - `UDIV_TIME`
  - `SMUL_TIME`
  - `COUNT_LEADING_ZEROS_0`
  - `UDIV_NEEDS_NORMALIZATION`
- External support symbol: `__clz_tab[256]`.
- The file contains many target-specific inline assembly blocks for architectures including AArch64, Alpha, ARM, x86, IA-64, MIPS, PowerPC, RISC-V, SPARC, SH, and others.

## Control flow
The header’s main control flow is preprocessor-driven target selection. It begins by establishing default word-size types if the includer has not done so, then enters a long architecture-dispatch chain keyed on compiler and CPU macros. Each target block defines the best available arithmetic primitives using builtins or inline assembly. After those target sections, the file converges into generic fallback logic: if `add_ssaaaa` or `sub_ddmmss` is still undefined, it synthesizes them in C; if only signed multiply exists, it derives unsigned multiply from it; if division support is absent, it falls back to the generic `__udiv_qrnnd_c` implementation and marks `UDIV_NEEDS_NORMALIZATION`; if no leading-zero primitive exists, it defines one using `__clz_tab`; and finally it derives trailing-zero counting from leading-zero logic when necessary.

## Dependencies
- Heavy dependence on GNU C preprocessor behavior, GCC builtins such as `__builtin_clz`, and inline assembly syntax.
- Assumes many architecture feature macros such as `__x86_64__`, `__riscv_mul`, `__sparc_v8__`, or `__FDPIC`.
- Uses `attribute_hidden` and explicit symbol visibility for some helper routines on certain targets.
- Requires external helper routines or tables in some configurations, notably `__clz_tab` and target-specific division helpers like `__udiv_qrnnd_16`.

## Integration points
This header is an internal arithmetic substrate for code that needs consistent multiword integer operations across targets, such as compiler runtime support, division helpers, or low-level numeric routines. Integration is entirely through macros, so consumers inherit target-specific implementations directly into their translation units. The explicit `UMUL_TIME` and `UDIV_TIME` constants also suggest use by higher-level code that chooses algorithms based on estimated primitive costs.

## Risks
- Because behavior is macro-based and target-specialized, debugging generated code can be difficult and small calling-context differences may change codegen subtly.
- Incorrect includer setup for `UWtype`, `UDWtype`, or `W_TYPE_SIZE` can silently invalidate the entire contract.
- Inline assembly constraints and clobbers are architecture-specific and brittle across compiler versions.
- Some operations are undefined or only conditionally defined for zero inputs, especially `count_leading_zeros` unless `COUNT_LEADING_ZEROS_0` exists.
- The fallback divide path depends on normalization rules and helper algorithms that are easy to misuse if callers assume the fast-path preconditions.

## Test/build signals
This header is rich in compile-time signals: architecture feature branches, builtin selection, symbol-visibility annotations, and fallback macro synthesis all surface portability issues during compilation. The explicit `UMUL_TIME`, `UDIV_TIME`, and `UDIV_NEEDS_NORMALIZATION` macros are also strong signals that downstream algorithm tuning depends on this header's selected implementation. There are no self-tests here, so validation comes from successful multi-architecture builds and runtime arithmetic regression tests elsewhere in the toolchain.
