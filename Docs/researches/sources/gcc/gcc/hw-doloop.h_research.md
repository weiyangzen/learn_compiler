# Research: sources/gcc/gcc/hw-doloop.h

## Purpose
Declares the data model and target callback interface for GCC's late hardware-loop reorganization pass.

## Important APIs/data structures
- `typedef struct hwloop_info_d *hwloop_info`.
- `struct hwloop_info_d`: captures loop blocks, nesting, incoming edges, head/tail/successor, loop-end instruction, iterator register, generated labels, depth, validity flags, control-flow facts, iteration-register usage, and `regs_set_in_loop`.
- `struct hw_doloop_hooks`:
  - `end_pattern_reg`
  - `opt`
  - `fail`
- Public driver declaration: `reorg_loops(bool, struct hw_doloop_hooks *)`.

## Control flow
The header documents the intended pipeline: target code calls `reorg_loops`, GCC discovers loops ending in doloop patterns, populates `hwloop_info_d`, then invokes `opt` for valid loops and `fail` for rejected ones, with innermost loops visited first.

## Dependencies
- Depends on GCC RTL, CFG, vector, bitmap, and hard-register-set types being visible to includers.
- Uses GTY annotations, `basic_block`, `edge`, `rtx_insn`, `rtx`, and `HARD_REG_SET`.

## Integration points
- Primary contract between generic RTL loop analysis and target-specific hardware loop lowering.
- `hwloop_info_d` is the structure target hooks inspect to decide if and how to transform a loop.

## Risks
- The struct carries many fields whose validity is phase-dependent; comments note that some facts are only reliable before or after target `opt`, so consumers must respect that sequencing.
- Because target hooks receive mutable loop state, accidental cross-field inconsistencies are possible if hooks assume more than the discovery phase guarantees.

## Test/build signals
- No direct tests.
- Structural correctness is checked indirectly by successful compilation of `hw-doloop.cc` and by target passes using the hook contract.
