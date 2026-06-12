# Research: sources/gcc/gcc/config/frv/frv-protos.h

## Purpose
Collects the FR-V backend's public function prototypes, predicates, and small helper structures for use by machine descriptions, generated code, and companion backend files.

## Important APIs/Data Structures
- Major backend hooks: `frv_expand_prologue`, `frv_expand_epilogue`, `frv_stack_info`, `frv_initial_elimination_offset`, `frv_select_cc_mode`.
- Expansion/emission helpers: block move/clear, branch and condition code helpers, move splitting, thunk/call helpers, `frv_asm_output_opcode`, `frv_final_prescan_insn`.
- If-conversion interfaces under `BB_HEAD`.
- Predicate surface for registers, immediates, memory operands, comparisons, conditional execution, PIC/small-data addressing, and accumulators.
- `struct frv_unspec` describes relocation unspec payloads.

## Control Flow
This file is declarative. Generated machine-description code and handwritten backend sources use the prototypes to call into FR-V implementation files.

## Dependencies
- Conditional sections depend on `RTX_CODE`, `TREE_CODE`, and `BB_HEAD`.
- Mirrors implementations expected in `frv.cc` and related sources.

## Integration Points
- It is the primary interface between FR-V machine descriptions and backend C++ helpers.
- The predicate declarations are especially important because `.md` files rely on their exact names/signatures.
- `frv_unspec` provides a shared interpretation for relocation-bearing `UNSPEC` RTL.

## Risks
- Very large surface area means prototype drift is a major maintenance hazard.
- Conditional declarations must match the compilation contexts of generated files precisely.

## Test/Build Signals
- Strongest signal is successful regeneration/compilation of FR-V machine-description code.
- Predicate or helper mismatches usually appear as compile failures during backend build or as malformed RTL during FR-V codegen tests.
