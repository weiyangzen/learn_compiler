# Research: sources/bpf-next/arch/arm/mm/pabort-v7.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/pabort-v7.S`
- Purpose: ARMv7 prefetch-abort entry with both fault address and status register capture.
- Key symbols/config: `v7_pabort` reads IFAR into `r0` and IFSR into `r1`, then jumps to `do_PrefetchAbort`.
- Dependencies/integration: Complements v7 fault handling where IFAR is architecturally available.
- Risks/study notes: Uses CP15 fault registers directly, so correct behavior depends on CPU mode/exception entry state preserving those values.
