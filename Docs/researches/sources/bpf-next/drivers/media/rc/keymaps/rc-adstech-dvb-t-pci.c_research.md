# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-adstech-dvb-t-pci.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-adstech-dvb-t-pci.c`
- Purpose: registers the ADS Tech Instant TV DVB-T PCI keymap.
- Important symbols: `adstech_dvb_t_pci[]`, `adstech_dvb_t_pci_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_ADSTECH_DVB_T_PCI`, module init/exit wrappers.
- Dependencies/integration: standard `rc-map.h` pattern; consumers select this map name from RC-core-capable drivers/userspace.
- Risks/study notes: legacy `RC_PROTO_UNKNOWN` means the decoder side is external to this file; correctness risk is entirely scancode-to-key assignment quality.
