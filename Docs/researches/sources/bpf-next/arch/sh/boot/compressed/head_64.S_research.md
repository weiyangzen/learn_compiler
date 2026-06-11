# Research: sources/bpf-next/arch/sh/boot/compressed/head_64.S

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/boot/compressed/head_64.S`
Purpose: SHmedia/64-bit compressed-loader entry that establishes TLB/cache state, clears BSS, decompresses, disables MMU again, and branches to decompressed kernel. Key symbols/config: fixed TLB macros (`MMUIR_*`, `MMUDR_*`), cache init values, `startup`. Dependencies/integration: depends on SH5 register/TLB headers and `decompress_kernel`. Risks/study notes: this is tightly coupled to early MMU/cache hardware state and hard-codes a jump to `CONFIG_MEMORY_START + 0x2000`; correctness depends on those boot ABI assumptions.
