# Research: sources/gcc/gcc/config/gcn/gcn-tree.cc

## Purpose
This file implements GCN-specific tree/GIMPLE lowering for OpenACC reductions and related shared-memory/private-data handling. Its main job is to replace generic reduction internal functions with target-aware code sequences that use GCN compare-and-swap builtins, global locks, and LDS-backed worker/gang storage.

## Important APIs/data structures
- Global state: `static GTY(()) tree global_lock_var`.
- Lock/address helper: `gcn_global_lock_addr`.
- Reduction update engines:
  - `gcn_lockless_update` for 32-bit and 64-bit cmp-and-swap loops,
  - `gcn_lockfull_update` for larger types via a global lock,
  - `gcn_reduction_update` dispatches between them.
- Worker-reduction storage helper: `gcn_goacc_get_worker_red_decl`.
- Internal-function expanders:
  - `gcn_goacc_reduction_setup`,
  - `gcn_goacc_reduction_init`,
  - `gcn_goacc_reduction_fini`,
  - `gcn_goacc_reduction_teardown`,
  - dispatcher `gcn_goacc_reduction`.
- Data-layout hooks: `gcn_goacc_adjust_private_decl`, `gcn_goacc_create_worker_broadcast_record`.

## Control flow
- `gcn_global_lock_addr` lazily creates a public external volatile `__reduction_lock` declaration and returns its address expression.
- `gcn_reduction_update` examines the reduced value’s type size:
  - 32-bit and 64-bit types go to `gcn_lockless_update`,
  - larger types go to `gcn_lockfull_update`.
- `gcn_lockless_update` rewrites a reduction into SSA/GIMPLE CFG form:
  - compute the reduction identity,
  - split blocks,
  - create a loop whose phi node tracks the expected memory value,
  - compute `write = expect OP var`,
  - call the `cmp_swap` builtin,
  - loop until observed value equals expected value.
- `gcn_lockfull_update` instead:
  - inserts a nop to ease block splitting,
  - emits a spin loop around `cmp_swap(&lock, 0, 1)`,
  - reads and updates the pointed accumulator through volatile memory refs,
  - writes the value back,
  - unlocks with `cmp_swap(&lock, 1, 0)`.
- The four `gcn_goacc_reduction_*` helpers each lower a specific GOACC internal function by reading call operands, creating temporary sequences in a gimplify context, optionally using LDS worker-reduction slots, and replacing the original call.
- `gcn_goacc_reduction` first punts vector-level reductions to `default_goacc_reduction`; otherwise it switches on the internal-function code and dispatches to the specialized expander.
- `gcn_goacc_adjust_private_decl` rewrites gang-private variables into LDS-qualified static objects and finalizes their assembler names.
- `gcn_goacc_create_worker_broadcast_record` constructs either a temporary pointer variable (receiver side) or a constant LDS pointer (sender side).

## Dependencies
- Depends on GCC tree/GIMPLE/CFG infrastructure: `gimple_stmt_iterator`, block splitting, edge creation, dominator maintenance, phi creation, loop objects, `gimplify_assign`, `fold_build*`, and OpenACC/OpenMP helper APIs.
- Uses GCN builtins via `gcn_builtin_decl`, especially `GCN_BUILTIN_CMP_SWAP` and `GCN_BUILTIN_CMP_SWAPLL`.
- Relies on `machine_function` fields such as `reduction_base`, `reduction_limit`, and `use_flat_addressing`, which are defined elsewhere in the GCN backend.

## Integration points
- Implements the GCN target hook declared in `gcn-protos.h` for GOACC reduction expansion.
- Interacts with backend-builtins registration (`gcn-builtins.def`) and with GCN-specific address-space/LDS handling.
- Affects OpenACC lowering late enough that it manipulates CFG, SSA names, and loop metadata directly.

## Risks
- This file performs nontrivial CFG surgery by hand; dominator, edge-flag, or phi mistakes would create malformed GIMPLE or subtle reduction miscompiles.
- The lockfull path uses a single global lock symbol, which can serialize unrelated reductions and depends on correct global-memory semantics.
- The lockless path relies on bitwise equality of cmp-and-swap values, including view-converted floating/complex cases.
- `gcn_goacc_adjust_private_decl` mutates declaration type/storage class in place, so any unexpected reuse of the original decl semantics could cause downstream confusion.

## Test/build signals
- OpenACC reduction tests across worker/gang/vector levels are the critical validation path.
- Compile-time verification would catch CFG/SSA form errors quickly if the transformations are malformed.
- Runtime tests should cover 32/64-bit lockless reductions, larger-type locked reductions, LDS worker storage, and gang-private variable handling.
