# Research: sources/bpf-next/drivers/dibs/Kconfig

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dibs/Kconfig`
- Purpose: declares the DIBS core driver and optional loopback device support.
- Key symbols/config: `CONFIG_DIBS` builds the `dibs` class/module; `CONFIG_DIBS_LO` enables a software-emulated `lo` DIBS device for same-OS testing.
- Dependencies/integration: `DIBS_LO` depends on `DIBS`; help text explicitly positions DIBS as an abstraction layer for DIBS devices and clients such as SMC.
- Risks/study notes: default is off for both options, so nothing in `drivers/dibs/` is reachable unless selected; loopback is test-oriented and not described as hardware-faithful.
