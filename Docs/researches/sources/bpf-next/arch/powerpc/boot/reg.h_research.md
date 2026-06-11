# Research: sources/bpf-next/arch/powerpc/boot/reg.h

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/reg.h`
Purpose: lightweight SPR/PVR access helpers. Key symbols: `mfpvr()`, `mfspr`, `mtspr`, `get_sp()`, `__stack_pointer`. Dependencies: inline assembly and PowerPC SPR numbering. Role: used in boot diagnostics, CPU-ID setup, and low-level helpers. Risks/study: `get_sp()` exposes the raw register variable, which is useful but architecture-coupled.
