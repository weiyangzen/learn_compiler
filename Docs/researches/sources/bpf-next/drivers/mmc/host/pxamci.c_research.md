# Research: sources/bpf-next/drivers/mmc/host/pxamci.c

Source group: `group-002320-9f774bd5f803`
Grouped report: `Docs/researches/groups/group-002320-9f774bd5f803_research.md`

## `sources/bpf-next/drivers/mmc/host/pxamci.c`
- Purpose: PXA2xx/PXA27x/PXA3xx MMC interface driver handling quirky hardware with mandatory clock stop/start, limited transfer observability, and DMA-based data movement.
- Important symbols/configuration: `struct pxamci_host` stores clock/power state, request pointers, interrupt mask, DMA channels for RX/TX, and platform-data hooks. `mmc_has_26MHz()` enables high-speed caps on newer PXA parts. OF support only parses generic MMC properties plus a PXA-specific detect-delay property.
- Data/command path: `pxamci_request()` stops the clock, configures data/DMA if present, then starts the command. `pxamci_cmd_done()` parses the odd response FIFO format and gates transition into data phase. `pxamci_data_done()` unmaps DMA, converts status bits to MMC errors, and sends STOP if needed. Write DMA on PXA27x is delayed until command completion due to erratum #91.
- Dependencies/integration: MMC core, regulator or GPIO/platform-data power control, GPIO CD/RO helpers, DMAEngine, CPU-type conditionals (`cpu_is_pxa*()`), and optional platform init/exit callbacks.
- Risks: SG count is forced to `NR_SG = 1` because the driver cannot know partial write progress; several silicon errata are encoded in-line; IRQ bits cannot be explicitly cleared, so masking discipline matters; DMA setup does not show strong failure unwinding after `dma_map_sg()`/prep failures.
- Study notes: the most important material is the hardware-quirk handling: response unpacking, clock-stop requirement, errata #42 and #91, and the choice to expose only one SG segment despite DMA support.
