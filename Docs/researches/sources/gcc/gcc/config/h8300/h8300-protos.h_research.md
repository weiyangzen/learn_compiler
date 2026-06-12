# Research: sources/gcc/gcc/config/h8300/h8300-protos.h

## Purpose
This header is the central prototype catalog for the H8/300 backend, declaring output helpers, expanders, CC-mode selectors, addressing predicates, frame/prologue helpers, pragma emitters, register-class helpers, and other target hooks shared across H8 source files.

## Important APIs/Data Structures
- RTL/output helpers under `#ifdef RTX_CODE`, including:
  - length calculators such as `compute_mov_length`, `compute_plussi_length`, `compute_a_shift_length`
  - assembly emitters such as `output_plussi`, `output_a_shift`, `output_a_rotate`, `output_logical_op`, `output_h8sx_shift`
  - expand/split helpers such as `h8300_expand_movsi`, `h8300_expand_store`, `expand_a_shift`, `expand_a_rotate`, `split_adds_subs`
  - analysis predicates like `same_cmp_preceding_p`, `byte_accesses_mergeable_p`, `h8300_move_ok`
- CC and shift classification:
  - `h8300_select_cc_mode`
  - optional `compute_plussi_cc`
  - `enum h8sx_shift_type` with `H8SX_SHIFT_NONE`, `H8SX_SHIFT_UNARY`, `H8SX_SHIFT_BINARY`
  - `h8sx_classify_shift`
- Tree-side helpers under `#ifdef TREE_CODE`:
  - `h8300_funcvec_function_p`
  - `h8300_eightbit_data_p`
  - `h8300_tiny_data_p`
- General target hooks:
  - prologue/epilogue and interrupt helpers
  - elimination/rename logic
  - pragma emitters `h8300_pr_interrupt`, `h8300_pr_saveall`
  - `h8300_reg_class_from_letter`, `h8300_insn_length_from_table`, `h8300_push_rounding`, `use_extvsi`

## Control Flow
The header itself has no executable flow, but it partitions declarations by GCC subsystem:
- `RTX_CODE`-guarded declarations are available when compiling RTL-oriented backend files.
- `TREE_CODE`-guarded declarations expose front-end/tree helpers only where tree definitions are present.
- Unconditional declarations cover target hooks used across multiple backend phases such as prologue expansion, register constraints, and pragma processing.

## Dependencies
- Assumes GCC internal types such as `rtx`, `rtx_insn`, `rtvec`, `tree`, `machine_mode`, `poly_int64`, `reg_class`, and `cpp_reader`.
- The optional `HAVE_ATTR_cc` guard shows coupling to generated attribute enums from the machine description.

## Integration Points
- Included broadly by H8 backend implementation files to keep function signatures consistent across instruction output, expansion, reload support, and frontend-target hooks.
- Connects generated MD code, backend C/C++ implementation files, and target pragmas through a single declaration surface.
- The declared `enum h8sx_shift_type` is an explicit shared contract between shift-classification logic and code-generation sites.

## Risks
- Because this header mirrors many cross-file backend entry points, stale prototypes can cause subtle ABI mismatches or compile failures.
- The conditional declarations depend on includers setting `RTX_CODE` or `TREE_CODE` appropriately; misuse can hide needed prototypes.
- The breadth of responsibilities means refactors elsewhere must update this file promptly to avoid desynchronization.

## Test/Build Signals
- Compile-time type checking is the primary signal; many inconsistencies would fail immediately when backend objects are built.
- Runtime/backend validation comes indirectly from H8 code-generation tests covering moves, shifts, logical ops, prologues, interrupts, and specialized addressing modes.
