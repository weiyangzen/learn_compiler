# Research: sources/bpf-next/arch/sparc/lib/U1memcpy.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/U1memcpy.S`
Very large UltraSPARC-I/II memcpy template with VIS-heavy large-copy logic and many exception-return helpers. Important macros/symbols are `FREG_FROB`, `MAIN_LOOP_CHUNK`, `STORE_SYNC`, `FINISH_VISCHUNK`, the numerous `U1_*` helper labels, and size splits at 16 bytes and `5 * 64`; large copies enter VIS mode, align destination to 64 bytes, and dispatch into one of eight alignment-specialized unrolled loops. Dependencies include `visasm.h`, `asi.h`, `linux/export.h`, and wrapper overrides; integration is as either `memcpy` or raw user-copy core. Risks are extreme complexity, reliance on VIS save/restore correctness, and fragile computed-jump layout.
