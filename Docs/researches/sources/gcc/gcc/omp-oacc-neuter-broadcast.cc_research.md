# Research: sources/gcc/gcc/omp-oacc-neuter-broadcast.cc

## Purpose
This pass implements OpenACC worker partitioning in GCC's middle end by converting worker-single regions into explicitly predicated control flow and broadcasting values from the active worker to inactive workers when required. It is the bridge between abstract partitioned execution markers and concrete SSA/CFG transformations that make worker-single semantics executable on device targets.

## Important APIs/Data Structures
- `struct parallel_g`: tree of discovered partitioning regions, with parent/child/sibling links, masks, block membership, fork/join markers, and optional record metadata used for broadcasts.
- `bb_stmt_map_t`: maps basic blocks to important GIMPLE markers or forced-singleton statements after CFG splitting.
- `omp_sese_split_blocks`: normalizes CFG blocks so fork/join markers, returns, control-flow statements, certain calls, and selected aggregate writes start their own blocks.
- `omp_sese_discover_pars` / `omp_sese_find_par`: discovers nested `parallel_g` regions from `IFN_UNIQUE_OACC_FORK` and `IFN_UNIQUE_OACC_JOIN` markers.
- `populate_single_mode_bitmaps`: computes which blocks execute in worker-single or vector-single modes.
- `find_ssa_names_to_propagate`, `find_partitioned_var_uses`, `find_gang_private_vars`, `find_local_vars_to_propagate`: analysis phase for deciding which SSA names and locals must be copied or broadcast.
- `worker_single_simple`: rewrites a block into `GOACC_single_start`-guarded execution with skip edges and PHIs for escaping SSA defs.
- `worker_single_copy`: more complex worker-single transformation that allocates sender/receiver records, inserts copy-in/copy-out/broadcast logic, and handles VDEF memory state.
- `neuter_worker_single`: recursive transformation driver over the discovered parallel tree.
- `oacc_do_neutering`: top-level orchestration over CFG discovery, propagation-record layout, shared-memory slot allocation, and transformation.
- `execute_omp_oacc_neuter_broadcast`: pass entry point; computes shared-memory requirements, queries target shared-memory layout, and skips neutering when `num_workers(1)`.
- `pass_omp_oacc_neuter_broadcast`: GIMPLE pass named `"omp_oacc_neuter_broadcast"`.

## Control Flow
- The pass starts by scanning the function for OpenACC reduction and private markers to size shared-memory requirements.
- If worker partitioning is meaningful, `oacc_do_neutering` executes:
  - split CFG blocks around partitioning-sensitive statements;
  - discover nested partition regions from OpenACC fork/join markers;
  - compute bitmaps for worker-single and vector-single execution;
  - collect SSA names and local variables that cross from single-worker definitions into partitioned uses;
  - build per-block record types describing broadcast payloads;
  - compute inter-block reachability and invert it to understand broadcast conflicts;
  - assign shared-memory offsets for each record using range packing and conflict avoidance;
  - rewrite relevant blocks with either simple neutering or copy/broadcast sequences.
- After transformation, the pass clears loop-closed SSA state, frees dominance info, and relies on pass TODO flags to update SSA and clean the CFG.

## Dependencies
- Heavy use of GCC middle-end infrastructure: CFG (`basic_block`, `split_block`, edges), SSA (`gphi`, `create_phi_node`, `tree-into-ssa`), GIMPLE walking/rewriting, loop metadata, and target hooks.
- Includes `omp-low.h` and `omp-offload.h`, tying the pass to broader OpenMP/OpenACC lowering.
- Depends on OpenACC target hooks:
  - `targetm.goacc.create_worker_broadcast_record`
  - `targetm.goacc.shared_mem_layout`
- Uses `IFN_UNIQUE_OACC_FORK`, `IFN_UNIQUE_OACC_JOIN`, `IFN_UNIQUE_OACC_PRIVATE`, and OpenACC reduction internal functions as its semantic markers.
- Uses splay trees and custom address-range packing to place broadcast records into shared memory.

## Integration Points
- Runs only for OpenACC offloaded functions with an OpenACC routine/offload attribute and a target backend that can build worker broadcast records.
- Consumes internal markers emitted earlier in the OpenACC lowering pipeline and rewrites them into executable CFG/SSA patterns before backend expansion.
- Cooperates with target shared-memory layout logic by fitting propagation records around reduction and gang-private allocations.
- Leaves the function in a form that later SSA cleanup, CFG cleanup, and backend lowering can process normally.

## Risks
- This is a high-risk transformation pass because it mutates CFG, SSA defs, PHIs, memory state, and target-shared-memory layout at once.
- Correctness depends on accurate partition discovery from `IFN_UNIQUE` markers; malformed marker structure would corrupt the derived `parallel_g` tree.
- Shared-memory overflow is possible and explicitly diagnosed with `error_at ("shared-memory region overflow")`.
- Aggregate and local-variable handling is conservative; certain writes are forced into fully partitioned mode or into broadcast records to avoid unsound partial propagation.
- The pass invalidates dominance information and clears loop-closed SSA state, which is a strong signal that follow-on passes must fully recompute analysis.
- Several sections rely on backend hooks and target semantics, so portability is limited: a backend without broadcast-record support will not run this pass at all.

## Test/Build Signals
- Pass registration signals:
  - required property: `PROP_cfg`
  - finish flags: `TODO_update_ssa | TODO_cleanup_cfg`
  - gate: `flag_openacc`, `targetm.goacc.create_worker_broadcast_record`, and an OpenACC attribute on the function
- Internal validation signals:
  - frequent `gcc_assert`, `gcc_unreachable`, and checking assertions on propagation-set cleanup
  - optional dump output before and after neutering, plus partition dumps with masks and block lists
  - explicit fatal diagnostic on shared-memory overflow
- Build signal: successful compilation requires a backend implementing the relevant GOACC target hooks and internal function set.
- There are no standalone tests in the file; verification comes from OpenACC worker-single execution, shared-memory accounting, and SSA/CFG consistency after the pass.
