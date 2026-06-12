# Research: sources/gcc/gcc/config/pru/pru-protos.h

## Purpose
This header declares the public interfaces and small shared data structures for the PRU backend, covering frame handling, branch emission, ctable support, pragmas, target passes, and ABI helpers.

## Important APIs/Data Structures
- `struct pru_ctable_entry { bool valid; HOST_WIDE_INT base; }` and global `pru_ctable[32]`.
- `struct pru_byterange { int start; int nbytes; }`.
- Prologue/epilogue and frame helpers: `pru_initial_elimination_offset`, `pru_can_use_return_insn`, `pru_expand_prologue`, `pru_expand_epilogue`, `pru_function_profiler`.
- RTL/codegen helpers: `pru_get_return_address`, branch-output helpers, compare helpers, doloop emission, ctable index helpers, `pru_fixup_jump_address_operand`.
- Front-end integration: `pru_register_pragmas`.
- Pass factories: `make_pru_tiabi_check`, `make_pru_minrt_check`.
- ABI query: `pru_return_in_memory`.

## Control Flow
- This file is declarative, but its `#ifdef RTX_CODE` and `#ifdef TREE_CODE` sections keep declarations visible only where the corresponding GCC internal types exist.
- The inline `pru_regno_ok_for_index_p` intentionally aliases base-register logic because PRU addressing is orthogonal.

## Dependencies
- Depends on GCC internal types such as `rtx`, `machine_mode`, `HOST_WIDE_INT`, `const_tree`, and pass classes.
- Implementations are distributed across the PRU backend sources.

## Integration Points
- Shared interface between PRU target headers, source files, and machine descriptions.
- Connects frontend pragmas, backend code generation, and target-specific passes through one declaration surface.

## Risks
- Prototype drift across multiple PRU source files would be easy to introduce.
- Global mutable state in `pru_ctable` is intentionally shared across pragma parsing and code generation, so ordering assumptions matter.

## Test/Build Signals
- Backend compile success is the immediate signal.
- Any PRU test involving pragmas, TI ABI validation, minrt validation, or ctable-based addressing indirectly exercises declarations from this header.
