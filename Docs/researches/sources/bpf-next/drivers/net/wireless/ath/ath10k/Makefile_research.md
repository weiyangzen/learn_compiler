# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/Makefile

Source group: `group-002720-f1828efbb471`
Grouped report: `Docs/researches/groups/group-002720-f1828efbb471_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/Makefile`
- Purpose: build definition for ath10k core and its bus-specific modules.
- Important symbols/config: `ath10k_core-y` lists the main protocol/firmware layers (`htc`, `htt`, `wmi`, `bmi`, `hw`, etc.); optional objects are added for spectral, testmode, tracing, thermal, LEDs, debugfs, PM/WoW, coredump, and CE. Separate final modules exist for PCI, SDIO, USB, and SNOC, with AHB built as an extra object under the PCI module.
- Dependencies/integration: this confirms ath10k’s layered design: common core + transport/bus adaptation. `ce.o`, `bmi.o`, and `ahb.o` belong to that boot/transport boundary.
- Risks/study notes: `CFLAGS_trace.o := -I$(src)` again signals special trace header inclusion. The fact that AHB is linked into `ath10k_pci.o` reflects code reuse, not literal PCI hardware dependency.
