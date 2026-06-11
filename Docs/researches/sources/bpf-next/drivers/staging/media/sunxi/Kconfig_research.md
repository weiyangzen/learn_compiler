# Research: sources/bpf-next/drivers/staging/media/sunxi/Kconfig

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/Kconfig`
Top-level staging-media menu gate for Allwinner Sunxi media drivers. It only exposes child Kconfig files for Cedrus and sun6i-isp when `VIDEO_SUNXI` is enabled, so integration is purely configurational. Risk is minimal; it is a visibility wrapper, not a build selector itself.
