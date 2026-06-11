# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_cfg.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_cfg.c`
- Purpose: Static hardware-configuration database and runtime selector for MDP5 revisions.
- Important symbols: multiple `static const struct mdp5_cfg_hw ..._config` tables describe block counts, base offsets, caps, LM instances, interface maps, performance inefficiency factors, and max clocks; global `const struct mdp5_cfg_hw *mdp5_cfg`; `mdp5_cfg_init()` picks a table by major/minor revision and publishes it.
- Dependencies/integration: Consumed by MDP5 KMS/CTL/plane/mixer code and by generated register headers via the exported global `mdp5_cfg`.
- Risks: `mdp5_cfg` is a single global pointer, so heterogeneous simultaneous MDP5 instances would conflict; correctness is table-driven, so a wrong revision mapping silently poisons all later register/block assumptions.
- Study notes: The config tables encode major architectural differences: SMP presence, source-split capability, DSC/CDM presence, cursor pipe counts, LM pairings, and virtual/writeback-capable mixers.
