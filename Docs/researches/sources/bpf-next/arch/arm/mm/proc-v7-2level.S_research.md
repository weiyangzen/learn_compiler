# Research: sources/bpf-next/arch/arm/mm/proc-v7-2level.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-v7-2level.S`
- Purpose: ARMv7 short-descriptor MMU primitives shared by v7 backends.
- Key symbols/config: TTBR flag definitions, `cpu_v7_switch_mm`, `cpu_v7_set_pte_ext`, memory attribute encodings in `PRRR`/`NMRR`, `v7_ttb_setup` macro, and `v7_crval`.
- Dependencies/integration: Consumed by higher-level v7 processor support; uses `mmid` macro and optional `CONFIG_PID_IN_CONTEXTIDR`.
- Risks/study notes: `cpu_v7_set_pte_ext` writes both Linux and hardware views of the PTE and flushes only in UP builds (`ALT_UP`). Understanding short-descriptor TEX/C/B encoding here is important for page attribute bugs.
