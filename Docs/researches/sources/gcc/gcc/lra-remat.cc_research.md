# Research: sources/gcc/gcc/lra-remat.cc

## Purpose
This file implements LRA rematerialization: replacing reloads from spilled pseudos with regenerated values when the original defining instruction is cheaply reproducible and still available. The pass aims to avoid memory loads for spill values by recognizing suitable candidate instructions, solving availability over the CFG, and inserting cloned insns at reload sites.

## Important APIs/Data Structures
- Candidate model:
  - `struct cand` with `index`, target `regno`, source `insn`, optional `reload_regno`, operand number `nop`, and per-regno candidate chaining.
  - `all_cands`, `regno_cands`, `insn_to_cand`, `insn_to_cand_activation`.
  - `cand_table` with `cand_hash` and `cand_eq_p` for structural deduplication.
- Per-basic-block data:
  - `class remat_bb_data`
  - bitmaps `changed_regs`, `dead_regs`, `gen_cands`, `livein_cands`, `pavin_cands`, `pavout_cands`, `avin_cands`, `avout_cands`
- Filters and builders:
  - `bad_for_rematerialization_p`
  - `operand_to_remat`
  - `create_cands`
  - `calculate_local_reg_remat_bb_data`
  - `calculate_livein_cands`
  - `calculate_gen_cands`
  - `calculate_global_remat_bb_data`
- Rewrite helpers:
  - `change_sp_offset`
  - `update_scratch_ops`
  - `do_remat`
- Public interface:
  - `int lra_rematerialization_iter`
  - `bool lra_remat(void)`

## Control Flow
`lra_remat` is the pass entry. It respects `flag_lra_remat` and the pass-count limit `LRA_MAX_REMATERIALIZATION_PASSES`, then initializes candidate maps, hash tables, BB data, and temporary bitmaps. `calculate_local_reg_remat_bb_data` first records per-BB changed and dead regs plus pseudos used via subregs. `create_cands` then scans insns to identify rematerializable definitions, including a two-insn pattern where an original defining insn feeds a later reload pseudo that is then spilled.

After candidate discovery, the pass computes:
- `livein_cands`: candidates whose input operands are live on BB entry,
- `gen_cands`: candidates not killed later in the same block,
- partial availability (`pavin/pavout`) via forward OR dataflow,
- full availability (`avin/avout`) via forward AND dataflow seeded from partial availability.

`do_remat` walks each block in forward order. At reload sites of the form hard-reg-or-unspilled-pseudo `<-` spilled pseudo, it checks whether an available active candidate exists for the spilled regno, whether candidate clobbers are compatible with currently live hard regs and the destination, temporarily substitutes the candidate output with the reload destination, reconstrains the candidate, clones the pattern, adjusts SP-relative elimination offsets if needed, rewrites scratch pseudos, inserts the new insn sequence, and deletes the reload.

## Dependencies
- LRA shared structures from `lra-int.h`, especially insn-recognition data, operand typing, and constraint support.
- Constraint machinery through `lra_constrain_insn`.
- DF framework and CFG iteration for forward availability solving.
- ABI information from `function-abi.h` to invalidate candidates across calls that clobber relevant hard-register inputs.
- Elimination support through `eliminate_regs_in_insn` when inserted remat code must be adjusted for differing SP offsets.
- IRA scratch handling for cloned scratch operands.

## Integration Points
- Consumes live-in/live-out and current register assignments built by earlier LRA subpasses.
- Produces new insns through `lra_process_new_insns`, so the rest of LRA sees rematerialization as just another RTL rewrite to reconstrain and analyze.
- Uses the same operand-recognition and alternative-constraining infrastructure as the main constraint pass, which keeps inserted remat insns target-valid.
- Interacts with elimination state via recorded `sp_offset` in `lra_insn_recog_data`, allowing cloned stack-relative expressions to stay correct at new insertion points.

## Risks
- Candidate safety is conservative but subtle: memory, `UNSPEC`, expensive arithmetic, dead inputs, subreg-based pseudos, overlapping hard regs, and call-clobbered inputs all need correct exclusion. Any missed kill condition can generate wrong code.
- The pass temporarily mutates candidate operands to test constraint satisfaction, then restores them. Metadata must stay synchronized across that probe.
- Availability is computed over current CFG and liveness only; if another pass changes those assumptions without rebuilding, candidate validity can go stale.
- Scratch pseudo cloning must register new scratch operands correctly or later passes may treat rematerialized insns inconsistently.

## Test/Build Signals
- Timevar instrumentation: `TV_LRA_REMAT`.
- Dump output includes:
  - `"******** Rematerialization #N: ********"`
  - candidate dumps with operand and regno metadata
  - per-BB changed/dead regs and candidate bitsets
  - optional full-function dump after successful rematerialization
- Assertions cover candidate structure, hard-register availability, and expected reload/remat patterns.
- The pass returns `true` only when it actually inserted rematerialization code and deleted reloads, which is a direct behavioral signal for surrounding LRA iteration logic.
