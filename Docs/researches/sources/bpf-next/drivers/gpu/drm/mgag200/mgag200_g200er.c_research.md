# Research: sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_g200er.c

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_g200er.c`
Purpose: G200ER-specific register init, tag FIFO reset, PLL programming, and a custom CRTC enable sequence. Important symbols: `mgag200_g200er_init_registers()`, undocumented `mgag200_g200er_reset_tagfifo()`, `mgag200_g200er_pixpllc_atomic_check()/update()`, custom `mgag200_g200er_crtc_helper_atomic_enable()`, and device create. Dependencies/integration: uses shared mode/format/gamma helpers but inserts FIFO reset before enabling display; uses BMC VGA output. Risks/study notes: the tag-FIFO reset bit is explicitly undocumented magic; unlike most other variants this path does not set PCI options here; atomic-enable ordering differs from the generic helper and matters for debugging.
