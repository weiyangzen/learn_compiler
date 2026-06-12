# Research: sources/gcc/gcc/genconditions.cc

## Purpose
`genconditions.cc` extracts every C condition attached to machine-description patterns, computes which ones are compile-time constants, and generates a C source file that both exposes an `insn_conditions[]` table and can emit a `(define_conditions ...)` form for downstream MD readers.

## Important APIs/Data Structures
- `saw_eh_return`: flag controlling whether generated code defines `HAVE_eh_return` before including `except.h`.
- `struct c_test` in generated output: `{ const char *expr; int value; }`.
- Shared condition registry from `gensupport.h`: `add_c_test`, `get_c_test`, traversal through `traverse_c_tests`.
- `write_header`: emits the heavy include preamble for the generated file.
- `write_one_condition`: formats one registered condition into the generated table using `__builtin_constant_p`.
- `write_conditions`: emits the table, its size, and the `insn_elision` enable flag for `gensupport.cc`.
- `write_writer`: emits a small `main` function that turns the C table back into `(define_conditions [...])`.

## Control Flow
`main` initializes the MD reader, scans every MD record, and calls `add_c_test (get_c_test (def), -1)` for each one. While scanning, it also looks for a named `eh_return` `DEFINE_INSN` or `DEFINE_EXPAND` to set `saw_eh_return`. After the scan it emits the header, the condition table, and the writer program. The generated table stores each condition string plus either its constant truth value or `-1` when compile-time folding is not possible. `write_writer` then serializes that table back into MD syntax for later generators to read.

## Dependencies
- Generator/runtime headers: `bconfig.h`, `system.h`, `coretypes.h`, `tm.h`, `rtl.h`, `errors.h`, `read-md.h`, `gensupport.h`.
- Uses the shared MD reader pointer `rtx_reader_ptr` for source-location comments and pretty-printing normalized C conditions.
- Generated code includes many target/backend headers such as `tm_p.h`, `function.h`, `recog.h`, `reload.h`, `tm-constrs.h`, and conditionally `except.h`.

## Integration Points
- Feeds later generators with an explicit `(define_conditions ...)` file so constant-false patterns can be elided safely.
- Coordinates with `gensupport.cc` via the emitted `insn_elision` flag/table contract mentioned in comments.
- `except.h` integration hinges on the discovered `eh_return` pattern.

## Risks
- The generated preamble intentionally includes many backend headers in generator context and disables checking macros; comments note this is necessary but not entirely safe.
- Condition strings are copied with custom escaping logic; malformed embedded text could disrupt generated C if upstream conventions change.
- The pipeline depends on GCC's support for `__builtin_constant_p` in static initializers; fallback behavior degrades all values to runtime-variable semantics.
- `eh_return` detection is name-based and limited to `DEFINE_INSN`/`DEFINE_EXPAND`.

## Test/Build Signals
- Successful execution requires valid MD input and writable stdout.
- Output should compile as a generated C file and, when built and run, emit a valid `(define_conditions [...])` form.
- Generator exit status is `FATAL_EXIT_CODE` on reader initialization failure or stdout error.
