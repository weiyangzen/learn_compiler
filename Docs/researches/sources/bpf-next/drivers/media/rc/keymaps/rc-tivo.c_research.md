# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-tivo.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-tivo.c`
Purpose: NEC32 keymap for TiVo remotes used with TiVo-branded IR transceivers, exported as `RC_MAP_TIVO`. Important details are support for checksum-passed alternate forms of some keys, broad DVR semantics (`KEY_MEDIA`, `KEY_VIDEO_NEXT`, thumbs as scroll up/down, Live TV, Guide, slow, aspect, clear), and explicit vendor-specific scancode space `0x3085xxxx`. Integration is central for the `mceusb` TiVo kit model. Risk: the file documents protocol oddities clearly; duplicate alternate scancodes are intentional compatibility entries, not mistakes.
