# Research: sources/bpf-next/arch/loongarch/include/asm/vdso/clocksource.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/vdso/clocksource.h`
- Purpose/keys: declares `VDSO_ARCH_CLOCKMODES` as `VDSO_CLOCKMODE_CPU`.
- Deps/role: tells generic VDSO time code that LoongArch uses direct CPU counter mode.
- Risks/notes: narrow but performance-critical policy knob.
