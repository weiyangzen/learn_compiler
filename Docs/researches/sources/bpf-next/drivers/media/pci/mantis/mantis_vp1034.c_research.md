# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_vp1034.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_vp1034.c`
- **Purpose/integration:** Board support for VP-1034 DVB-S/DSS using `mb86a16`. Adds `vp1034_set_voltage()` that drives LNB polarization through GPIO bits 13/14 and a frontend attach path via `mb86a16_attach`.
- **Risks/study notes:** Voltage control is explicit GPIO sequencing plus a final `MANTIS_GPIF_DOUT` write; correctness depends on board wiring, not just demod API calls. `SEC_VOLTAGE_OFF` logs but does not actually change GPIO state.
