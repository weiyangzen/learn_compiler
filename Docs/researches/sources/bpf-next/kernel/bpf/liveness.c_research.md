# Research: sources/bpf-next/kernel/bpf/liveness.c

Source group: `group-003903-8ea123d44cad`
Grouped report: `Docs/researches/groups/group-003903-8ea123d44cad_research.md`

## `sources/bpf-next/kernel/bpf/liveness.c`

Purpose: implements verifier-side dataflow analyses for stack-slot liveness across subprograms/callbacks and register liveness across instructions. This is analysis code, not runtime BPF execution code.

Important symbols/configuration:
- Stack liveness state is rooted in `struct bpf_liveness`, `struct func_instance`, and per-instruction/per-frame masks in `struct per_frame_masks`.
- `bpf_stack_liveness_init()/free()`, `analyze_subprog()`, `compute_subprog_args()`, and `update_instance()` compute fixed-point stack-read / must-write / live-before sets.
- `struct arg_track` models FP-derived provenance through registers and spilled stack slots, including precise offsets, frame-known-but-offset-imprecise, and fully imprecise frame masks.
- `bpf_insn_successors()` and `bpf_jmp_offset()` define CFG successor logic used by both stack and register liveness passes.
- Register liveness uses `struct insn_live_regs` and `bpf_compute_live_registers()`.

Dependencies:
- Deeply coupled to verifier internals: `struct bpf_verifier_env`, `subprog_info`, `cfg.insn_postorder`, `insn_aux_data`, helper/kfunc summaries, callback detection, and verbose logging.
- Uses custom stack-bitset operations (`spis_*`) and callgraph metadata such as `subprog_topo_order`.

Integration role:
- Feeds verifier decisions about which stack slots/registers are live before an instruction.
- Handles subprog calls and callback-style helpers specially so ancestor-frame accesses are propagated correctly across call boundaries.
- Stores results in `env->insn_aux_data[i].live_regs_before` and query caches used by `bpf_stack_slot_alive()`.

Risks:
- This code is algorithmically dense and easy to break with subtle off-by-one or merge-lattice mistakes.
- Precision vs conservatism tradeoffs are explicit: imprecise FP-derived pointers often widen to “all slots in frame(s) may be read,” which can preserve safety but hurt precision/performance.
- Complexity guard `subprog_calls > 10000` prevents runaway recursive analysis; new callback patterns could pressure this limit.
- Successor computation and per-callsite instance reuse/merging must stay aligned with verifier CFG and call semantics.

Study notes:
- Read in phases: CFG successor logic, `arg_track` lattice, forward arg-provenance analysis, stack access recording, recursive subprog/callback analysis, then backward register liveness.
- The key idea is that stack liveness is inferred indirectly from FP-derived pointer provenance and helper/kfunc access summaries.
- `func_instance` is per `(depth, callsite)` rather than per subprog, because the same subprog can be called with different caller-frame relationships.
