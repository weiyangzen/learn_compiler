# Research: sources/bpf-next/arch/mips/include/asm/sn/kldir.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/kldir.h`
- Purpose: generic kernel low-directory entry definition and fixed offsets for directory fields.
- Important symbols: `KLDIR_MAGIC`, `KLDIR_ENT_SIZE`, `KLDIR_MAX_ENTRIES`, and `struct kldir_ent_s` with offset/pointer/size/count/stride metadata.
- Integration: a common metadata format used by `sn/addrs.h` and platform-specific `sn0/kldir.h` to locate other low-memory firmware structures.
- Risks/study notes: the last 16 bytes are reserved but documented as partition-info storage for some entries, so consumers should not assume they are inert padding.
