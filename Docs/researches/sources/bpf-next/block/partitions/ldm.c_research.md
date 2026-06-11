# Research: sources/bpf-next/block/partitions/ldm.c

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/block/partitions/ldm.c`
Core Windows LDM dynamic-disk parser: it validates an MBR with type `0x42`, parses `PRIVHEAD`, `TOCBLOCK`, and `VMDB`, decodes variable-length `VBLK` records into typed lists, reassembles fragmented records, and finally creates partitions belonging to the current disk. Dependencies are `ldm.h`, UUID/list helpers, MSDOS partition definitions, and the generic partition I/O helpers; major risks are manual offset arithmetic in `ldm_relative()`, many version/layout assumptions, partial tolerance of inconsistent backups (`FIXME` cases), and fixed-size tokenization of fragmented VBLKs; study the validation chain (`ldm_validate_*`), `ldm_parse_vblk()`, and fragment commit logic.
