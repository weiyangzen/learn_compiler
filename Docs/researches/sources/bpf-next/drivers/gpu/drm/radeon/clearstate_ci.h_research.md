# Research: sources/bpf-next/drivers/gpu/drm/radeon/clearstate_ci.h

Source group: `group-001775-db5efca7d102`
Grouped report: `Docs/researches/groups/group-001775-db5efca7d102_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/clearstate_ci.h`
- Provides CI-family clear-state data in the same descriptor-driven format as Cayman/Evergreen, but with CI-specific register spans, default values, and extent boundaries.
- Important symbols are `ci_SECT_CONTEXT_def_1` through `_7`, `ci_SECT_CONTEXT_defs`, and `ci_cs_data`; unlike Cayman/Evergreen, only `SECT_CONTEXT` is exposed here.
- Dependency is `clearstate_defs.h`; the arrays use `unsigned int` rather than `u32`, matching the descriptor type but differing stylistically from sibling files.
- Integration role is per-ASIC default-state metadata for CI command/state handling, probably consumed where driver code must know valid/reset values for context registers.
- Risks include massive literal tables, many HOLE placeholders, and subtle generation-specific defaults such as `PA_CL_CLIP_CNTL`, `PA_SU_SC_MODE_CNTL`, and streamout/color-surface layout differences that are easy to regress if copied between families.
- Study note: this file is a good diff target against `clearstate_cayman.h` to isolate architectural changes specific to CI/Sea Islands state programming.
