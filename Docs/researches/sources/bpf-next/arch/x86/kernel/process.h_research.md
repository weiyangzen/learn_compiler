# Research: sources/bpf-next/arch/x86/kernel/process.h

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/process.h`
- Purpose: small shared header for extra context-switch work.
- Important symbols/config: declaration of `__switch_to_xtra()` and inline `switch_to_extra()`.
- Dependencies/integration: reads thread flags and static branch `switch_to_cond_stibp`; avoids calling the slow path unless `_TIF_WORK_CTXSW_*` bits require it.
- Risks: this inline is performance-critical and encodes the optimization that ignores pure `TIF_SPEC_IB` differences when conditional STIBP is off.
- Study notes: this is the fast-path gate in front of the heavier logic in `process.c`.
