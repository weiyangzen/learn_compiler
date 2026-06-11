# Research: sources/bpf-next/arch/loongarch/include/asm/vermagic.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/vermagic.h`
- Purpose/keys: module vermagic arch string composition from family `"LOONGARCH "` and kernel width.
- Deps/role: affects module load compatibility checks.
- Risks/notes: build-time string ABI; width mismatch prevents module insertion.
