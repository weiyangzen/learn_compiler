# Research: sources/bpf-next/arch/x86/events/intel/uncore_nhmex.c

Source group: `group-000910-78a280bc8ebc`
Grouped report: `Docs/researches/groups/group-000910-78a280bc8ebc_research.md`

## `sources/bpf-next/arch/x86/events/intel/uncore_nhmex.c`
- Purpose: Nehalem-EX/Westmere-EX specific uncore PMU backend with multiple box types and unusually complex extra-register constraints.
- Important symbols/config: per-box MSR maps and raw event masks for U/C/B/S/M/R/W boxes; `nhmex_uncore_*` `intel_uncore_type` instances; custom ops/config routines such as `nhmex_bbox_hw_config`, `nhmex_mbox_hw_config`, `nhmex_mbox_get_constraint`, and `nhmex_rbox_get_constraint`.
- Dependencies: generic uncore framework from `uncore.h`, MSR access, perf extra-register machinery, and topology helpers for cbox count capping.
- Integration role: supplies the platform-specific `uncore_msr_uncores` table for NHMEX/WSMEX and implements all special event-routing/match-mask programming rules the common framework cannot express.
- Risks: highest-complexity area in this subset. Shared register allocation for Mbox/Rbox uses custom bit-packed refcount semantics and can rewrite event selectors to alternate equivalent fields. Regressions here are likely subtle and event-specific.
- Study notes: study by box type, not top-to-bottom. `mbox` and `rbox` are the difficult parts because they multiplex extra registers; `ubox/cbox/wbox` are comparatively straightforward. Watch the NHMEX vs WSMEX split via `uncore_nhmex`.
