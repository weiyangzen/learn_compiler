# Research: sources/gcc/gcc/rtl.cc

## Purpose
This is the main implementation file for generic RTL object metadata and utility routines. It materializes tables derived from `rtl.def`, allocates and copies `rtx`/`rtvec` objects, compares RTL trees structurally, classifies instruction bodies, emits allocation statistics, and provides runtime checking diagnostics for malformed RTL access.

## Important APIs and data structures
- Metadata tables generated from `rtl.def`:
  - `rtx_length`
  - `rtx_name`
  - `rtx_format`
  - `rtx_class`
  - `rtx_code_size`
- Allocation/statistics support:
  - `rtvec_alloc`
  - `shallow_copy_rtvec`
  - `rtx_size`
  - `rtx_alloc_stat_v`
  - `rtx_alloc`
  - `dump_rtx_statistics`
- Copy and comparison utilities:
  - `shared_const_p`
  - `copy_rtx`
  - `shallow_copy_rtx`
  - `rtx_equal_p`
  - `rtvec_all_equal_p`
  - `rtvec_series_p`
- Instruction classification:
  - `classify_insn`
- Runtime diagnostics when checking is enabled:
  - `rtl_check_failed_*`
  - `cwi_check_failed_bounds`
  - `rtvec_check_failed_bounds`
  - `rtl_check_failed_flag`
- Supporting global state includes allocation counters and flags like `generating_concat_p` and `currently_expanding_to_rtl`.

## Control flow
- At file load/compile time, macro expansion over `rtl.def` builds the code metadata arrays. This is the central contract between declarative RTL code definitions and executable utility logic.
- `rtvec_alloc` allocates GC-managed vectors, zeroes their elements, records the element count, and optionally accumulates statistics.
- `rtx_size` special-cases variable-sized node forms such as `CONST_WIDE_INT`, `CONST_POLY_INT`, and `SYMBOL_REF` with block info; otherwise it defers to `RTX_CODE_SIZE`.
- `copy_rtx` performs a recursive copy with selective sharing:
  1. Share inherently unique or canonical nodes like `REG`, `PC`, labels, constants, and some hard-register clobbers.
  2. For copyable nodes, allocate a new object and recursively duplicate operands according to the `rtx_format` string.
  3. Preserve or skip fields according to operand type, leaving backpointers and unused fields unchanged.
- `shallow_copy_rtx` copies raw bytes for one node level and then clears the `used` flag for most noninsn nodes to avoid propagating stale bookkeeping.
- `rtx_equal_p` is structural equality with callback-based rewriting support. It first handles trivial cases and code/mode mismatches, then special-cases a small set of nodes, and finally walks operands using the format string, recursing for `e`/`E` operands and comparing scalars directly.
- `classify_insn` infers whether an RTL body should live in an `INSN`, `JUMP_INSN`, `CALL_INSN`, or `CODE_LABEL`, with generator-mode allowances for `UNKNOWN`.
- The `rtl_check_failed_*` routines all funnel invalid access conditions into `internal_error` with highly specific diagnostics, making malformed RTL usage fail loudly in checking builds.

## Dependencies
- Uses `rtl.def` as its primary schema input and also includes `insn-notes.def` and `reg-notes.def` for note-name tables.
- Depends on GCC GC allocation (`ggc_alloc_*`), host/target configuration, diagnostics, and RTL accessor macros from `rtl.h`.
- Non-generator builds additionally rely on `rtlhash.h` and `diagnostic-core.h`; generator builds swap in `bconfig.h` and `errors.h`.

## Integration points
- Nearly every backend component that allocates, inspects, prints, compares, or validates RTL depends on services implemented here.
- `rtl-tests.cc` directly exercises several of these behaviors, especially dump-related object creation and constant semantics.
- `movement.cc` and RTL SSA code consume top-level predicates and macros defined around the metadata this file creates, even when they do not call its functions directly.
- The arrays generated here provide the descriptive backbone used by pretty printers, readers, validators, and machine-description generators.

## Risks
- The macro-driven linkage between `rtl.def` and these arrays must stay perfectly aligned. A bad format string or class in `rtl.def` can corrupt copying, printing, size computation, or validation across the compiler.
- `copy_rtx` and `rtx_equal_p` both rely on operand-format discipline. New operand format characters or new node shapes require synchronized updates here.
- Selective sharing rules are semantically important, especially for `CLOBBER`, `CONST`, and unique constant nodes. Over-sharing or over-copying can break register renaming, canonicalization, or memory usage assumptions.
- The statistics counters use global mutable state. They are diagnostic only, but any future concurrency assumptions would need care.

## Test/build signals
- This file is foundational, so compile success across generator and compiler builds is a major signal.
- `sources/gcc/gcc/rtl-tests.cc` provides direct regression coverage for dumping, repeated vectors, constants, and jump-related classification.
- Checking-enabled builds provide additional validation through the `rtl_check_failed_*` code paths, which turn latent misuse into immediate internal errors.
