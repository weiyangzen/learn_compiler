# Research: sources/bpf-next/sound/isa/gus/gus_dram.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gus_dram.c`
- User-buffer DRAM/ROM read-write helpers for GUS memory access.
- `snd_gus_dram_write()` / `snd_gus_dram_read()` chunk copies through a 256-byte stack buffer; InterWave paths use bulk `insb/outsb` with `SNDRV_GF1_GB_MEMORY_CONTROL`, while legacy GF1 falls back to bytewise `snd_gf1_poke/peek`.
- Depends on low-level GF1 memory-address helpers and usercopy APIs; spinlock coverage only wraps the port programming/data burst portions.
- Integration role: backend for procfs memory dumps and any user-visible DRAM access tooling.
- Risks/study notes: partial copies return `-EFAULT`; legacy bytewise path is slow. ROM/RAM selection is explicit and must be restored correctly on InterWave.
