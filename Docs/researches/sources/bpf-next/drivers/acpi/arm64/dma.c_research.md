# Research: sources/bpf-next/drivers/acpi/arm64/dma.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/arm64/dma.c`
- Purpose: ARM64 ACPI DMA setup helper for devices, combining generic ACPI DMA ranges with IORT-derived limits.
- Important symbols/configuration: `acpi_arch_dma_setup()`.
- Dependencies: ACPI DMA range lookup, IORT DMA limit lookup, generic DMA mask helpers.
- Integration role: normalizes `dma_mask`, populates `dma_range_map` when firmware describes one, and clamps `dma_mask`/`coherent_dma_mask`/`bus_dma_limit` to the tightest discoverable limit.
- Risks: if bus code forgot to initialize `dma_mask`, the function coerces it to `coherent_dma_mask` but emits a warning. Existing `dma_range_map` short-circuits all further work.
- Study notes: fallback to `iort_dma_get_ranges()` only happens when `acpi_dma_get_range()` returns `-ENODEV`, not on arbitrary failures.
