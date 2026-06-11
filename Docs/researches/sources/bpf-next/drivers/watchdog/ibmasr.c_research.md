# Research: sources/bpf-next/drivers/watchdog/ibmasr.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/ibmasr.c`
- Purpose: IBM Automatic Server Restart driver for several IBM server platforms, exposing a misc watchdog interface and handling several board-specific ASR register layouts.
- Key symbols/config: DMI-based board detection into `ASMTYPE_*`, platform-specific base/read/write addresses and toggle/disable masks, helpers `asr_toggle()`, `asr_enable()`, `asr_disable()`, module param `nowayout`.
- Dependencies/integration: no watchdog core; init uses DMI strings to choose hardware type, then reserves fixed I/O region and registers `/dev/watchdog`.
- Risks/study notes: timeout is fixed in hardware (`WDIOC_GETTIMEOUT` always returns 256); hardware access model varies significantly between TOPAZ/JASPER/PEARL/JUNIPER/SPRUCE; the driver is entirely global-state based and assumes a single ASR device.
