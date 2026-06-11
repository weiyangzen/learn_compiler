# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/Makefile

Source group: `group-002781-d3a530675995`
Grouped report: `Docs/researches/groups/group-002781-d3a530675995_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/Makefile`
Purpose: object composition for the `b43legacy` module.  
Important symbols/configuration: always includes core, PHY/radio, sysfs, and xmit objects; conditionally adds `leds.o`, `debugfs.o`, `dma.o`, and `pio.o` based on Kconfig; exports the final module as `b43legacy.o`.  
Dependencies/integration: mirrors `Kconfig` feature switches exactly; build graph shows `main.o` as coordinator with transport/debug/LED submodules.  
Risks/study notes: transfer-mode objects are independently selectable, so code must keep DMA/PIO stubs valid under partial builds.
