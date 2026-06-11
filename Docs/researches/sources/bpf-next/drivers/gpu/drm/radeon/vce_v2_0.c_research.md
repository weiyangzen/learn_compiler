# Research: sources/bpf-next/drivers/gpu/drm/radeon/vce_v2_0.c

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/vce_v2_0.c`
- Purpose: VCE v2.0 clock-gating policy and resume-time memory setup.
- Important symbols/configuration: separate helpers for software CG, dynamic CG, and full disable; `vce_v2_0_enable_mgcg()` currently hardwires `sw_cg = false`, preferring dynamic gating; `vce_v2_0_resume()` uses 40-bit BAR programming and enables trap interrupts.
- Dependencies/integration: used by newer Radeon ASIC paths; exported MGCG hook matches `vce.h`.
- Risks: debug-only `sw_cg` knob is dead code in normal flow; dynamic-vs-software gating differences are encoded in register bit twiddling with minimal abstraction.
- Study notes: compare with v1.0 to see the shift from firmware-signature/start logic to mostly gating/resume deltas in this excerpt.
