# Research: sources/bpf-next/arch/microblaze/lib/memcpy.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/lib/memcpy.c`
C optimized `memcpy()` for aligned and misaligned copies, with endian-specific word-reassembly when source and destination offsets differ. It is only used under `CONFIG_OPT_LIB_FUNCTION`; key risk is performance/correctness sensitivity on cores without barrel shifters, which the comments explicitly call out.
