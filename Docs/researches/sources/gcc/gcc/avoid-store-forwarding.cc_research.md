# Research: sources/gcc/gcc/avoid-store-forwarding.cc

## Purpose
`avoid-store-forwarding.cc` implements an RTL optimization pass that detects expensive store-to-load forwarding patterns and rewrites them to avoid microarchitectural penalties. The pass looks for small stores that feed a later larger load from the same base address, then tries to move the stores after the load while reconstructing the loaded register value with bit-insert instructions or, in full-coverage cases, by eliminating the load entirely.

## Important APIs/Data Structures
- `pass_data_avoid_store_forwarding` and `pass_rtl_avoid_store_forwarding`: register the RTL pass and gate it on `flag_avoid_store_forwarding && optimize >= 1`.
- `store_forwarding_analyzer`: main per-function worker with:
  - `is_store_forwarding(...)`
  - `process_store_forwarding(...)`
  - `avoid_store_forwarding(basic_block)`
  - `update_stats(function *)`
  - `compute_bb_live_after(basic_block)` for lazily populated live-out hard-register sets.
- `generate_bit_insert_sequence(store_fwd_info *, rtx dest)`: synthesizes the bit-insert instruction sequence needed after the load.
- `record_hard_reg_clobbers(...)`: `note_stores` callback used to detect hard-register clobbers, especially side-effect clobbers like flags.
- `m_bb_live_after`: `hash_map<rtx_insn *, HARD_REG_SET>` used to reject transformations whose inserted instructions clobber registers live at the insertion point.
- Consumes `store_fwd_info` records declared in `avoid-store-forwarding.h` for each candidate store.

## Control Flow
1. Pass execution:
   `pass_rtl_avoid_store_forwarding::execute()` defers DF rescans, initializes alias analysis, constructs a `store_forwarding_analyzer`, iterates `FOR_EACH_BB_FN`, and runs `avoid_store_forwarding(bb)` on each block.
2. Per-basic-block scan:
   `avoid_store_forwarding(bb)` skips non-speed-optimized blocks, clears cached liveness, then walks instructions in program order while maintaining a vector of candidate stores.
3. Candidate collection and invalidation:
   - Simple stores (single-set memory writes without side effects or nested memory reads) are recorded as `store_fwd_info`.
   - Candidates are flushed when the pass sees throwing instructions, unknown-size memories, non-simple memory accesses, or writes that may invalidate store addresses.
   - An RTL-distance cutoff is enforced through `param_store_forwarding_max_distance` unless set to zero.
4. Load handling:
   When a simple load is encountered, the pass scans candidate stores in reverse order and classifies them:
   - exact forwarding candidates via `is_store_forwarding(...)`,
   - partial/illegal cases due to write dependence or true dependence,
   - rejected vector/scalar mixes that would produce non-canonical RTL.
   If at least one forwarding candidate exists and no partial conflict remains, `process_store_forwarding(...)` is attempted.
5. Transformation:
   `process_store_forwarding(...)`:
   - detects overlapping store coverage and bails out if byte ranges overlap,
   - determines whether the load can be eliminated when stores fully cover it,
   - builds temporary move/save/store-back instructions and bit-insert sequences,
   - checks recognizability of generated RTL,
   - computes cumulative target cost,
   - rejects if inserted code clobbers a live hard register,
   - asks `targetm.avoid_store_forwarding_p(...)` whether the rewrite is profitable,
   - emits the replacement sequence, rescans DF for the load, and deletes original stores (and possibly the load).
6. Statistics:
   `update_stats()` reports detected and avoided cases via `statistics_counter_event`.

## Dependencies
- Core RTL and target interfaces: `rtl.h`, `emit-rtl.h`, `recog.h`, `target.h`, `rtlanal.h`, `expr.h`, `expmed.h`.
- CFG and pass infrastructure: `backend.h`, `cfgrtl.h`, `tree-pass.h`, `predict.h`.
- Alias and dependence analysis: `alias.h`, `df.h`.
- Register and mode handling: `regset.h`, `regs.h`, `insn-config.h`, `memmodel.h`.
- `avoid-store-forwarding.h` for the candidate record layout.
- GCC globals/params/hooks:
  - `flag_avoid_store_forwarding`
  - `param_store_forwarding_max_distance`
  - `targetm.avoid_store_forwarding_p`
  - `dump_file`

## Integration Points
- Registered as an RTL optimization pass via `make_pass_rtl_avoid_store_forwarding(gcc::context *)`.
- Depends on target-specific profitability via `targetm.avoid_store_forwarding_p(...)`, so targets can opt in/out or apply architecture-specific heuristics.
- Uses DF simulation and alias analysis rather than inventing private analyses, which aligns it with existing RTL pass conventions.
- Works at basic-block scope only; it does not attempt cross-block motion and relies on canonical per-block instruction ordering and dataflow.

## Risks
- Correctness is sensitive to dependence handling. The pass explicitly rejects overlapping stores and partial-forwarding situations because "last writer wins" semantics are difficult to preserve.
- Generated bit-insert sequences must be recognizable and free of memory references; otherwise the transformation is abandoned. Backend pattern coverage therefore directly affects optimization coverage.
- Hard-register clobber detection is essential on targets whose synthesized sequences clobber flags or other fixed registers. If liveness information is stale or incomplete, rewrites could miscompile.
- The pass only handles constant-size memories and simple single-set instructions. Complex address modes, unknown sizes, throwing ops, inline asm, and vector/scalar mismatches fall out of scope.
- Profitability is delegated to the target hook. Poor target heuristics can under- or over-apply the transform.

## Test/Build Signals
- Pass registration data names the pass `avoid_store_forwarding` and assigns `TV_AVOID_STORE_FORWARDING`, making it visible in GCC pass dumps/timevars.
- The gate depends on `flag_avoid_store_forwarding`, so option-enabled testing can isolate this pass.
- `dump_file` diagnostics cover detection, rejection reasons, and emitted rewrite sequences, providing strong dump-based regression signals.
- `statistics_counter_event` records counts for detected and avoided cases, which can be checked in stats-enabled builds.
- `TODO_df_finish` in `pass_data_avoid_store_forwarding` signals that DF cleanup is part of the pass contract.
