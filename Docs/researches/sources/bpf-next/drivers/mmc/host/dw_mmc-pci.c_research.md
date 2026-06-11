# Research: sources/bpf-next/drivers/mmc/host/dw_mmc-pci.c

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/dw_mmc-pci.c`
- Purpose: PCI wrapper for Synopsys DW MCI, instantiating the generic core on a PCI device.
- Important symbols/config: fixed vendor/device IDs, `DW_MCI_CAPABILITIES`, and `dw_mci_pci_probe()` which allocates `dw_mci`, maps BAR 2, seeds defaults (`fifo_depth`, `detect_delay_ms`, `bus_hz`), and calls `dw_mci_probe()`.
- Dependencies: PCI core, generic `dw_mmc.c`, runtime PM ops exported as `dw_mci_pmops`.
- Integration role: minimal transport/bus adaptation for the common DW MMC engine.
- Risks: hard-coded `bus_hz = 33 MHz` and `fifo_depth = 32` assume the PCI device matches those defaults. No per-board quirks beyond common caps.
- Study notes: useful as the simplest host instantiation path for the DW core.
