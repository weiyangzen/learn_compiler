# Research: sources/bpf-next/drivers/media/dvb-frontends/lnbh29.c

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lnbh29.c`
Driver for the STMicroelectronics LNBH29 LNB supply controller, structurally similar to LNBH25 but with a single DATA register and two-byte config buffer. Key logic is in `lnbh29_set_voltage()` and `lnbh29_read_vmon()`, which map `SEC_VOLTAGE_*` to `LNBH29_VSEL_*`, wait for soft-start, and reject overcurrent/monitor fault states.

Integration is via `lnbh29_attach()`, which stores private state in `fe->sec_priv` and overrides `release_sec` and `set_voltage`. Risks/study notes: config address is also shifted right by one, status validation only checks `OLF|VMON`, and the driver exports with `EXPORT_SYMBOL` rather than `EXPORT_SYMBOL_GPL`.
