# Research: sources/gcc/libffi/include/ffi_cfi.h

## Purpose
This header abstracts call frame information directives for libffi assembly files. It lets the same assembly sources emit unwind metadata when the assembler supports `.cfi_*` directives and collapse to no-ops otherwise.

## Important APIs/Data Structures
The file defines macro wrappers such as `cfi_startproc`, `cfi_endproc`, `cfi_def_cfa`, `cfi_offset`, `cfi_restore`, `cfi_window_save`, `cfi_personality`, and `cfi_escape`. The single controlling feature flag is `HAVE_AS_CFI_PSEUDO_OP`.

## Control Flow
The header is a single compile-time branch. If `HAVE_AS_CFI_PSEUDO_OP` is defined, each macro expands to the corresponding assembler directive; otherwise each macro expands to nothing, allowing the assembly source to compile without conditional clutter.

## Dependencies
It depends entirely on configure-time detection of assembler support, which is set in `configure.ac` via `GCC_AS_CFI_PSEUDO_OP`. The consumers are assembly sources such as the ARM, AArch64, and Alpha stubs in this work item.

## Integration Points
This header is included from architecture assembly backends to keep unwind annotations portable across toolchains. It is especially relevant to closure entry points and call trampolines where libffi synthesizes nontrivial stack frames that debuggers and unwinders need to understand.

## Risks
If configure overestimates assembler support, these macros will emit directives the assembler cannot parse. If it underestimates support, the code still builds but loses unwind metadata, which can degrade exceptions, stack traces, or sanitizer/debugger behavior.

## Test/Build Signals
The main signal is whether assembly files that include `ffi_cfi.h` assemble cleanly on the target toolchain. Secondary signals are unwind-aware debugging or exception propagation working through libffi-generated call/closure frames when `HAVE_AS_CFI_PSEUDO_OP` is enabled.
