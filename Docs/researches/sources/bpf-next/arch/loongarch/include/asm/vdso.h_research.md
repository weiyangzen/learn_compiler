# Research: sources/bpf-next/arch/loongarch/include/asm/vdso.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/vdso.h`
- Purpose/keys: defines `struct loongarch_vdso_info` with VDSO image pointer/size, sigreturn offset, and code mapping, plus global `vdso_info`.
- Deps/role: kernel-side metadata for mapping and locating the LoongArch VDSO.
- Risks/notes: comment says code/data mappings but struct only exposes one mapping field here; actual data mapping likely handled elsewhere.
