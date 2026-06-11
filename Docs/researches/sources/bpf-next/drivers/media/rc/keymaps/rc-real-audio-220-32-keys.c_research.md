# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-real-audio-220-32-keys.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-real-audio-220-32-keys.c`
Purpose: legacy keymap for the Zogis Real Audio 220 32-key remote, registered as `RC_MAP_REAL_AUDIO_220_32_KEYS`. The layout emphasizes radio/source/stereo selection, prev/next/timeshift, record/play/pause, and standard numeric/channel/volume controls. Integration remains standard rc-map registration. Risk: `KEY_POWER2` rather than `KEY_POWER` and `KEY_AUDIO` for stereo mode are deliberate but product-specific semantics.
