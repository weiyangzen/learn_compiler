# Research: sources/bpf-next/block/partitions/ldm.h

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/block/partitions/ldm.h`
Header for the LDM parser defining on-disk magic values, VBLK type/flag constants, fixed offsets within the LDM database, and the in-memory structs (`privhead`, `tocblock`, `vmdb`, `vblk`, `ldmdb`) that `ldm.c` fills. It is effectively the format contract for the parser, so the main risks are fixed-size/endian assumptions and tight coupling between these constants and the byte-offset parsing code in `ldm.c`; study this first before reading any `ldm_parse_*()` function.
