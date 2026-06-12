# Research: sources/gcc/libgcc/config/xtensa/xtensa-config-builtin.h

## Purpose
This header re-exports Xtensa hardware and ABI configuration macros from compiler builtins (`__X...`) to the names expected by the Xtensa HAL interface (`XCHAL_...`, `XSHAL_...`, `XTHAL_...`). It gives libgcc and other runtime code a compatibility layer so code written against the HAL macro surface can compile without a separate generated HAL header.

## Important APIs and Data Structures
The file consists entirely of macro remapping. Each public HAL-style macro is first undefined and then rebound to its builtin-backed counterpart. The substantive groups are:
- Endianness and ISA capability flags, such as `XCHAL_HAVE_BE`, `XCHAL_HAVE_DENSITY`, `XCHAL_HAVE_CONST16`, `XCHAL_HAVE_L32R`, `XCHAL_HAVE_LOOPS`, and `XCHAL_HAVE_WINDOWED`.
- Arithmetic/FP feature flags, such as `XCHAL_HAVE_MUL32`, `XCHAL_HAVE_DIV32`, `XCHAL_HAVE_FP`, `XCHAL_HAVE_DFP`, and their reciprocal/div/sqrt variants.
- Cache/MMU/debug parameters, such as `XCHAL_ICACHE_SIZE`, `XCHAL_DCACHE_LINESIZE`, `XCHAL_HAVE_MMU`, `XCHAL_NUM_IBREAK`, and `XCHAL_DEBUGLEVEL`.
- ABI-selection macros, notably `XSHAL_ABI`, `XTHAL_ABI_WINDOWED`, and `XTHAL_ABI_CALL0`.

There are no functions or runtime data structures. The header’s API is the macro namespace itself.

## Control Flow
There is no runtime control flow. Preprocessor control is limited to the include guard and the repeated `#undef` / `#define` pattern that ensures any previous definition of the HAL macro is replaced by the builtin-backed value.

The effective “flow” is compile-time only: source files include this header, use `XCHAL_*` / `XSHAL_*` names in conditional compilation or constant expressions, and the compiler substitutes builtin values associated with the configured Xtensa target.

## Dependencies
The file depends on the compiler predefining the `__XCHAL_*`, `__XSHAL_*`, and `__XTHAL_*` macros. Those are target configuration builtins emitted by the Xtensa toolchain frontend. If the compiler does not define them, this header will expand references to undefined macros.

It has no direct include dependencies beyond standard preprocessing; its value comes from matching the Xtensa HAL naming contract mentioned in the comments.

## Integration Points
This header is an integration adapter between GCC’s builtin target-configuration mechanism and code that expects Tensilica/Xtensa HAL macro names. It is likely consumed by libgcc target sources and potentially other runtime support code that wants a stable macro API independent of whether the original HAL headers are present.

The ABI macros are particularly important integration points because they let build logic and target code distinguish windowed versus call0 ABI behavior at compile time, which feeds directly into choices like whether the custom Xtensa unwinder is needed.

## Risks
The header is mechanically simple but tightly coupled to the builtin macro inventory. If GCC changes, removes, or adds Xtensa builtin macros, this compatibility header must be updated manually. Missing remaps can lead to subtle feature-detection skew where some code sees an outdated capability surface.

Another risk is that the header intentionally overwrites any prior definitions of the HAL macros. That is useful for consistency inside libgcc, but it can mask conflicts if another included header provided different values from an external HAL package.

## Test and Build Signals
Compilation on Xtensa targets is the main build signal: preprocessor-based feature checks should resolve cleanly, and code that tests `XCHAL_HAVE_WINDOWED` or `XTHAL_ABI_CALL0` should follow the expected branch without needing external HAL headers.

A useful runtime-adjacent signal is indirect: files that conditionally compile different implementations based on these macros, such as ABI-specific unwind or runtime support code, should select the correct variant for the configured Xtensa core. There are no file-local tests here.
