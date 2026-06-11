# Research: sources/bpf-next/arch/sparc/lib/NG4memcpy.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NG4memcpy.S`
Niagara-4 memcpy template optimized around 128-byte thresholding, block-init stores, and a VIS fallback for large unaligned-source copies. Important symbols/configuration are `FPU_ENTER`, `NON_USER_COPY`, the override macros, and the large-path alignment logic that first aligns destination to 8 and then 64 bytes before using `STORE_INIT`; smaller paths handle 32-byte/8-byte/byte granularities. Dependencies include `visasm.h`, `asi.h`, `Memcpy_utils`-style exception labels, and wrapper-provided `PREAMBLE`. Risks are substantial: mixed VIS and non-VIS paths, exception fixups by name, and no overlap safety.
