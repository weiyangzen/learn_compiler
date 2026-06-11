# Research: sources/bpf-next/lib/raid6/loongarch_simd.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/loongarch_simd.c`
- LoongArch LSX/LASX RAID6 syndrome and XOR-syndrome backends, implementing both P and Q updates directly with vector ops.
- Each backend exports a `struct raid6_calls` with priority `0`, deliberately allowing scalar competition; the GF multiply-by-2 step is open-coded with sign-mask, shift, and `0x1d` reduction. Risk: performance policy is intentionally conservative because future microarchitectures may not favor vector code.
