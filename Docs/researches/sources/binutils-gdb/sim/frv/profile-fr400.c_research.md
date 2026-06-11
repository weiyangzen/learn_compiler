# Research: sources/binutils-gdb/sim/frv/profile-fr400.c

Source group: `group-000613-1f437af9bb5d`
Grouped report: `Docs/researches/groups/group-000613-1f437af9bb5d_research.md`

## `sources/binutils-gdb/sim/frv/profile-fr400.c`
- Purpose: FR400-specific timing/profiling model for FRV simulator execution units, enabled only under `WITH_PROFILE_MODEL_P`.
- Important symbols/config: `fr400_model_insn_before/after` snapshot per-VLIW state; many static bitset helpers track prior uses of FRs/ACCs (`cur_fp_load`, `cur_fr_p4`, `cur_fr_p6`, `cur_acc_p2`, `cur_acc_p4`) inside `MODEL_FR400_DATA`; exported unit handlers are named `frvbf_model_fr400_u_*`.
- Core modeling pattern: pass 1 (`FRV_INSN_MODEL_PASS_1`) computes stalls by waiting on registers/resources and sometimes reducing busy counts when special reuse rules apply; pass 2 writes latencies/ptimes/resource occupancy (`update_*_latency`, `update_*_ptime`, `update_*_resource_latency`).
- Dependencies/integration: built on `SIM_CPU`, `IDESC`, `FRV_PROFILE_STATE`, `CPU_MODEL_DATA`, `CPU_PROFILE_STATE`, VLIW slot lookup via `CPU_VLIW`, plus a large set of simulator helpers for GR/FR/ACC/CCR/resource waits. Many handlers delegate to `frvbf_model_fr500_u_*`, so FR400 is implemented partly as deltas over FR500 behavior.
- Notable behavior: custom branch penalty model (`frvbf_model_fr400_u_branch`) adds taken/prediction/alignment penalties; media handlers distinguish several micro-pipelines (`p2`, `p4`, `p6`) and special-case quad/dual register groupings with `DUAL_REG`.
- Risks: the file is dense and repetition-heavy, so copy/paste divergence is easy; correctness depends on delicate busy-count adjustments being restored symmetrically; many rules encode table-driven hardware behavior in handwritten control flow, making regression review difficult.
- Study notes: useful anchor points are `fr400_model_insn_before/after`, `frvbf_model_fr400_u_idiv`, `frvbf_model_fr400_u_fr_load`, and the media-unit family, which show the overall latency-accounting style reused throughout the file.
