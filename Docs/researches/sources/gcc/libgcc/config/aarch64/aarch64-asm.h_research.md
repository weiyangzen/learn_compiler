# Research: sources/gcc/libgcc/config/aarch64/aarch64-asm.h

## Purpose
This header centralizes AArch64 assembly helper macros used by several `libgcc` assembly sources, including entry/exit wrappers, visibility directives, `variant_pcs`, and GNU property note emission for BTI/PAC/GCS.

## Important APIs/Data Structures
Important macros are `variant_pcs`, `HIDDEN`, `SYMBOL_TYPE`, `GNU_PROPERTY`, `ENTRY_ALIGN`, `ENTRY`, and `END`. It also defines feature flags `BTI_FLAG`, `PAC_FLAG`, and `GCS_FLAG`, plus instruction snippets `BTI_C`, `PACIASP`, and `AUTIASP`.

## Control Flow
Its behavior is purely preprocessor-based. It conditionally emits `.note.GNU-stack` and `.note.gnu.property` sections for Linux/FreeBSD and changes function prologue/epilogue snippets depending on branch-protection defaults advertised by the compiler.

## Dependencies
It depends on `auto-target.h` feature macros such as `HAVE_AS_VARIANT_PCS` and the compiler-provided `__ARM_FEATURE_*_DEFAULT` macros.

## Integration Points
All listed AArch64 assembly files include this header. The unwind-visible PAC annotations and GNU property notes influence both linker metadata and unwinder interpretation of return-address signing.

## Risks
A mismatch between compiler defaults and actual assembler/linker support would affect all included assembly sources. Because it injects sections globally, subtle changes here can alter ABI metadata for multiple objects at once.

## Test/Build Signals
Expected signals are successful preprocessing/assembly under different branch-protection configurations and emitted ELF notes on Linux/FreeBSD when BTI/PAC/GCS are enabled.
