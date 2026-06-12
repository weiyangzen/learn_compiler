# Research: sources/gcc/gcc/df.h

## Purpose
`df.h` is the public contract for GCC's RTL dataflow subsystem. It defines the problem model, ref/insn/reg metadata structures, flags, inline accessors, and the external APIs used to create, query, update, dump, and verify dataflow information.

## Important APIs/data structures
- Core enums:
  - `df_problem_id`: registered dataflow analyses such as `DF_SCAN`, `DF_LR`, `DF_RD`, `DF_CHAIN`, and others.
  - `df_flow_dir`: forward/backward/none.
  - `df_ref_class`, `df_ref_type`, `df_ref_flags`, `df_ref_order`: classify refs and their storage/order semantics.
- Function-pointer typedefs (`df_alloc_function`, `df_transfer_function`, `df_dump_*`, `df_verify_solution_*`, etc.): define the plug-in surface of a dataflow problem.
- `df_problem`: static descriptor for one analysis problem, including lifecycle callbacks, dump hooks, dependency link, BB-info size, and `timevar_id_t`.
- `dataflow`: runtime instance for a problem, holding block-local storage, transfer-function dirtiness, problem-local data, and lifecycle flags.
- Ref metadata:
  - `df_base_ref`, `df_artificial_ref`, `df_regular_ref`, `union df_ref_d`, `typedef df_ref`.
  - `df_mw_hardreg` for multiword hard-register tracking.
  - `df_insn_info` for per-insn chains and local UID.
  - `df_link` for DU/UD chain nodes.
  - `df_ref_info` and `df_reg_info` for dense ref tables and per-reg chains.
- Global controller `class df_d`: holds all active problems plus scan-owned shared state such as global ref tables, insn tables, boundary bitmaps, hard-reg counters, deferred-rescan sets, and scheduling flags.
- BB-local result holders: `df_scan_bb_info`, `df_rd_bb_info`, `df_md_bb_info`, `df_lr_bb_info`, `df_live_bb_info`, `df_word_lr_bb_info`, `df_mir_bb_info`.
- Exported APIs span lifecycle (`df_add_problem`, `df_finish_pass`, `df_remove_problem`), solving (`df_analyze`, `df_simple_dataflow`, `df_worklist_dataflow`), scan maintenance (`df_scan_blocks`, `df_insn_rescan`, `df_update_entry_exit_and_calls`), querying (`df_find_def`, `df_find_use`, `df_bb_regno_*`), debugging/dumping, and per-problem registration (`df_rd_add_problem`, `df_lr_add_problem`, etc.).

## Control flow
- The header describes a layered system:
  - `df_problem` supplies static callbacks.
  - `dataflow` is one instantiated problem.
  - `df_d` is the global owner that stores all active problems and the shared scan state.
- Scan runs first conceptually: `DF_SCAN` populates the shared ref/insn/reg tables in `df_d`.
- Solver-oriented problems are then added and analyzed through exported routines such as `df_add_problem`, `df_analyze_problem`, and `df_analyze`.
- Incremental update flow is also explicit in the API surface: rescan one insn, defer rescans, change BB membership, recompute entry/exit state, then re-run dependent analyses as needed.
- Query helpers and inline accessors assume these structures remain synchronized; many macros/accessors expose direct storage rather than hiding it behind abstract methods.

## Dependencies
- Includes `regset.h`, `alloc-pool.h`, and `timevar.h`, so the contract assumes GCC bitmap/regset containers, pool allocators, and pass timing infrastructure.
- Refers to many GCC core types that are forward-declared or expected from surrounding includes: `basic_block`, `edge`, `rtx`, `rtx_insn`, `loop`, `bitmap`, `machine_mode`, and `FILE`.
- Several declarations are conditional or frontend-facing, such as chain building, note handling, and word-subreg live tracking.

## Integration points
- `df.h` is the bridge between the scan implementation (`df-scan.cc`) and every consumer that queries or mutates dataflow state.
- It also ties multiple problem implementations together by standardizing callback signatures and runtime storage.
- The header exposes `extern class df_d *df` and problem-specific add hooks, so backend passes can both inspect shared scan results and activate specific analyses on demand.
- Dump and verification APIs integrate the dataflow layer with GCC's debugging/checking culture.

## Risks
- The header exposes many internal structures directly. This improves performance and flexibility but makes invariants easy to violate from callers.
- There are multiple partially overlapping flags (`df_scan_flags`, `df_changeable_flags`, `df_chain_flags`) whose combinations affect behavior across files.
- Dense ref tables, reg chains, and per-insn chains have ordering modes and subset-analysis semantics that callers need to respect.
- Because this is a broad contract, changes to struct layout or callback expectations can ripple across many dataflow problem implementations.

## Test/build signals
- The contract bakes in verification and dump entry points, showing that checking builds and diagnostics are first-class validation mechanisms.
- `timevar_id_t` in `df_problem` indicates each problem participates in GCC pass timing.
- There are no tests in this header; build signal comes from all DF implementations compiling against the contract and runtime verifiers succeeding.
