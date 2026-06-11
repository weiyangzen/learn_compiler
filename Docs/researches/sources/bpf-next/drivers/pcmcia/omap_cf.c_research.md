# Research: sources/bpf-next/drivers/pcmcia/omap_cf.c

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/omap_cf.c`
Purpose: OMAP16xx CompactFlash socket driver using fixed CF controller registers and static 2 KB mem/attr/io windows. Important symbols: register definitions around `CF_BASE`; poll/IRQ detect flow in `omap_cf_timer()`/`omap_cf_irq()`; `omap_cf_get_status()` always reports 3.3V CF when present; `omap_cf_set_socket()` controls reset only; probe configures chipselect, I/O remapping, pin mux, and registers a socket. Dependencies: OMAP1 SoC IO/mux helpers, platform resources, `pci_remap_iospace()`, static mapping ops. Integration role: adapts the OMAP16xx CF controller into the generic PCMCIA socket layer, primarily for CF memory cards rather than broader PCMCIA devices. Risks/study notes: comments explicitly warn timings are CF-oriented and unsuitable for many I/O cards; platform data only supplies chipselect segment; removal is tied to `platform_driver_probe()` semantics and uses `__refdata`/`__exit_p` to avoid section warnings.
