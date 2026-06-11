# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-snapstream-firefly.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-snapstream-firefly.c`
Purpose: keymap for the SnapStream Firefly X10 RF remote, registered as `RC_MAP_SNAPSTREAM_FIREFLY` with `RC_PROTO_OTHER`. The table mixes media-center navigation with application launch keys (`KEY_AUDIO`, `KEY_IMAGES`, `KEY_DVD`, `KEY_TV`, `KEY_VIDEO`), letter keys A-D, and vendor/mouse-style functions. Integration likely depends on a non-IR transport that still feeds rc-core. Risk: `RC_PROTO_OTHER` and RF-specific semantics mean this is less reusable than IR-centric maps and more dependent on the matching hardware driver.
