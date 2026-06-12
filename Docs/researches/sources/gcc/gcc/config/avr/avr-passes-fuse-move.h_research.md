# Research: sources/gcc/gcc/config/avr/avr-passes-fuse-move.h

## Purpose
This header provides the data structures and helper logic used by the AVR fuse-move optimization pass implementation. It models known register values, candidate instruction “plies”, abstract byte-level values, and per-basic-block state for searching cheaper constant/materialization and move-fusion sequences.

## Important APIs/data structures
- Template helper `elt0_getter` for normalizing `HARD_REG_SET` access.
- `struct memento_t`, which tracks known byte values in GPRs and supports application of instructions and value queries.
- `struct ply_t`, representing one optimization step or one/two emitted instructions, with cost, source/destination masks, and dump helpers.
- `struct plies_t`, a bounded collection of `ply_t` candidates with emission helpers.
- `struct absint_val_t` and `class absint_byte_t`, a small abstract-interpretation model for byte values and simple expressions.
- `struct bbinfo_t`, which holds per-basic-block state, recursive search scratch space, and entry points like `optimize_one_function`, `optimize_one_block`, `get_plies`, and `find_plies`.

## Control flow
- `memento_t` updates known register state via `apply`, `apply_insn`, and `apply_insn1`, clearing any fixed-register knowledge afterward.
- `ply_t` encapsulates candidate transformations, computes source/destination masks, checks commutativity or override relations, and can dump human-readable semantics with current known values.
- `absint_byte_t` canonicalizes simple byte expressions (`SET`, `NOT`, `SIGN_EXTEND`, `AND`, `IOR`, `XOR`, `PLUS`), folds constants, and can search for alternative register-based forms from a `memento_t`.
- `bbinfo_t` organizes recursive search for best `plies_t` solutions per basic block and stores toggles controlling what transformations are attempted.

## Dependencies
- Heavy dependence on GCC RTL and register infrastructure: `rtx`, `rtx_insn`, `HARD_REG_SET`, `machine_mode`, basic blocks, and dump machinery.
- AVR-specific helper APIs and constants such as `AVRasm`, `gprmask_t`, register numbering predicates, and logging macros from `avr-log.cc`.
- Designed to be included by `avr-passes.cc`, as the file comment states.

## Integration points
- Supplies the internal algorithmic substrate for an AVR optimization pass rather than a standalone compilation unit.
- Consumes backend logging facilities for debug dumps and statistics.
- Works on post-RTL/per-basic-block state and is tightly coupled to AVR register semantics and instruction selection.

## Risks
- The header contains substantial algorithmic logic and stateful data manipulation, so debugging and maintenance cost are high.
- Bounded arrays such as `std::array<ply_t, 50>` and stack-based search structures trade predictability for a risk of silent truncation; the code already logs when `plies_t` is full.
- Correctness depends on precise modeling of register overlap, instruction semantics, and abstract-value folding.

## Test/build signals
- RTL optimization regression tests are the main behavioral validation.
- Dump/log output from this pass is an important diagnostic signal because the header contains extensive dump support.
- Compile-time integration with `avr-passes.cc` is necessary because this header declares but does not define every referenced type or emitted-instruction helper.
