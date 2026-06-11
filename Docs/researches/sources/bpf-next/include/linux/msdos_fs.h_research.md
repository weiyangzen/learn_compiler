# Research: sources/bpf-next/include/linux/msdos_fs.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/msdos_fs.h`
- Minimal FAT/MS-DOS filesystem helper wrapper around UAPI definitions.
- Important symbol: `fat_valid_media(u8 media)` accepts `0xf0` and all values `>= 0xf8`.
- Integration role: callers can validate the media descriptor byte from boot sectors using a shared inline.
- Risks/study notes: tiny but protocol-specific; valid-media rules are encoded directly, so format compatibility depends on this exact predicate.
