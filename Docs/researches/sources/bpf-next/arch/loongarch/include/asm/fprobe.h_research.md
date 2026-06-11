# Research: sources/bpf-next/arch/loongarch/include/asm/fprobe.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/fprobe.h`
Opt-out header for compact fprobe header encoding. It explicitly `#undef`s `ARCH_DEFINE_ENCODE_FPROBE_HEADER` because LoongArch kernel object addresses do not have enough fixed high bits for that scheme. Integration is with generic fprobe infrastructure.
