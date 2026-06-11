# Research: sources/bpf-next/drivers/media/Makefile

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/Makefile`
- Purpose: build orchestration for media subsystem objects and subtree ordering.
- Important symbols/config: unconditional `obj-y` ordering for `i2c/`, `tuners/`, `rc/`, common/platform/pci/usb/mmc/firewire/spi/test-drivers; conditional links for `mc/`, `v4l2-core/`, `dvb-core/`, `cec/`, `radio/`.
- Dependencies/integration: ordering matters, especially I2C before other drivers and RC before media drivers; `CONFIG_MEDIA_CONTROLLER`, `CONFIG_VIDEO_DEV`, `CONFIG_DVB_CORE`, `CONFIG_CEC_CORE` drive inclusion.
- Risks/study notes: this file encodes link-order assumptions; changing subtree order can break builtin-driver probe dependencies or symbol availability.
