# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-terratec-slim.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-terratec-slim.c`
Purpose: NECX keymap for the 7x4 TerraTec slim remote, exposed as `RC_MAP_TERRATEC_SLIM`. Compared with slim-2, it adds navigation, record/playpause/stop, channel/volume, snapshot, EPG, and escape. Integration is the normal rc-map flow. Risk/study note: comments identify a fixed NEC extended address `0x02bd`, which is useful when correlating with raw captures or with similarly addressed remotes like Total Media In Hand.
