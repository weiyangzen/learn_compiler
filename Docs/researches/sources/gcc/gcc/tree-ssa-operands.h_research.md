# Research: sources/gcc/gcc/tree-ssa-operands.h

## Purpose
This header defines the public interface and core lightweight data structures for GCC’s tree SSA operand cache. It gives other middle-end code the types, macros, and function declarations needed to read and manipulate per-statement defs/uses, PHI operands, operand-cache lifecycle, and immediate-use debugging helpers.

## Important APIs/Data Structures
- Operand pointer abstractions:
  - `typedef tree *def_operand_p;`
  - `typedef ssa_use_operand_t *use_operand_p;`
- Linked-list node for statement use operands:
  - `struct use_optype_d`
- Per-function operand memory block:
  - `struct ssa_operand_memory_d`
- Per-function cache state:
  - `struct ssa_operands`
  - fields include `operand_memory`, `operand_memory_index`, `ssa_operand_mem_size`, `ops_active`, and `free_uses`
- Accessor and mutation macros:
  - `USE_FROM_PTR`
  - `DEF_FROM_PTR`
  - `SET_USE`
  - `SET_DEF`
  - `USE_STMT`
  - `USE_OP_PTR`
  - `USE_OP`
- PHI convenience macros:
  - `PHI_RESULT`
  - `SET_PHI_RESULT`
  - `PHI_ARG_DEF_PTR`
  - `PHI_ARG_DEF`
  - `SET_PHI_ARG_DEF`
  - `SET_PHI_ARG_DEF_ON_EDGE`
  - `PHI_ARG_DEF_FROM_EDGE`
  - `PHI_ARG_DEF_PTR_FROM_EDGE`
  - `PHI_ARG_INDEX_FROM_USE`
- Declared lifecycle and utility functions:
  - `init_ssa_operands`
  - `fini_ssa_operands`
  - `verify_ssa_operands`
  - `free_stmt_operands`
  - `update_stmt_operands`
  - `swap_ssa_operands`
  - `verify_imm_links`
  - dump/debug helpers
  - `unlink_stmt_vdef`

## Control Flow
1. Clients include this header to gain access to operand pointer types and cache-management declarations.
2. Function-level setup and teardown happen through `init_ssa_operands` and `fini_ssa_operands`.
3. Statement-level maintenance flows through `update_stmt_operands` after mutations and `free_stmt_operands` when cached operand nodes must be released.
4. Passes and utilities inspect or rewrite operands via the inline accessors/macros, especially the PHI helpers and `SET_USE`/`SET_DEF`.
5. Verification and debugging paths call the declared checking and dump routines when SSA operand integrity is in doubt.

## Dependencies
- Depends on GCC internal types such as `tree`, `gimple`, `ssa_use_operand_t`, and `struct function`.
- Uses GTY annotations on storage structs, tying the header into GCC’s garbage-collection and PCH machinery.
- Assumes the immediate-use infrastructure and GIMPLE accessor APIs are available from surrounding GCC headers.

## Integration Points
- This is the stable include surface between operand-cache implementation in `tree-ssa-operands.cc` and the rest of the tree-SSA middle end.
- PHI macros connect the generic operand cache to CFG edge-sensitive SSA manipulation code.
- The `ssa_operands` struct embeds directly in `function->gimple_df`, so many passes rely on this header’s layout staying consistent with the implementation.

## Risks
- The macro-heavy interface is efficient but easy to misuse because it exposes raw pointers and mutating operations with little type-level protection.
- Structural changes to `ssa_operands`, `use_optype_d`, or accessor macros would ripple widely through optimizer code that includes this header.
- Because the header exposes intrusive operand representations, callers can violate invariants if they bypass the maintenance routines in the implementation file.

## Test/Build Signals
- Build signal is broad: many SSA passes include this header, so declaration or layout mistakes would surface quickly as widespread compile failures.
- Runtime integrity signals come from the declared verifier and dump functions; this header advertises that operand correctness is expected to be checked explicitly in debug workflows.
- The presence of PHI and immediate-use macros indicates this interface is exercised by both ordinary statement rewrites and CFG-sensitive SSA transformations.
