# Research: sources/bpf-next/arch/arm/mm/pabort-v6.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/pabort-v6.S`
- Purpose: ARMv6 prefetch-abort entry that captures hardware fault status before dispatch.
- Key symbols/config: `v6_pabort` passes `r4` as fault address in `r0` and reads IFSR via `mrc p15,0,r1,c5,c0,1`.
- Dependencies/integration: Branches to `do_PrefetchAbort`; selected by v6 processor support rather than legacy abort tables.
- Risks/study notes: Fault address still comes from saved context, not IFAR, so debugging depends on architectural abort semantics for v6.
