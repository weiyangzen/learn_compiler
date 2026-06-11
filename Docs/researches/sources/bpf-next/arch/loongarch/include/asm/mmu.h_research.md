# Research: sources/bpf-next/arch/loongarch/include/asm/mmu.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/mmu.h`
- Purpose/keys: defines `mm_context_t` as per-mm ASID state (`asid[NR_CPUS]`) plus a `vdso` pointer.
- Deps/role: consumed by `mm_struct` and MMU context switching code to track per-CPU address-space tags and VDSO placement.
- Risks/notes: minimal structure means most policy lives elsewhere; ASID array scaling is tied directly to `NR_CPUS`.
