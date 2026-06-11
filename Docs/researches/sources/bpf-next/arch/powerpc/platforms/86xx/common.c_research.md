# Research: sources/bpf-next/arch/powerpc/platforms/86xx/common.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/86xx/common.c`
- Purpose/role: common OF device publication and timebase initialization for 86xx platforms.
- Key symbols/deps: `mpc86xx_common_ids`, `mpc86xx_common_publish_devices()`, `mpc86xx_time_init()` enabling `HID0_TBEN` after zeroing TB.
- Risks/study notes: `time_init` is a distinct 86xx requirement and is installed by several machine definitions rather than globally.
