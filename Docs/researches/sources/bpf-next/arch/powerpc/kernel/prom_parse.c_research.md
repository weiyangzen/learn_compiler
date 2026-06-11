# Research: sources/bpf-next/arch/powerpc/kernel/prom_parse.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/prom_parse.c`
Purpose: helper to decode PowerPC DMA window properties from OF nodes.

Important symbols/configuration: `of_parse_dma_window()` reads bus number, DMA address cells, and size cells using `ibm,#dma-address-cells`/`ibm,#dma-size-cells` overrides, falling back to standard OF cell counts.

Dependencies/integration: uses generic OF property APIs and `of_read_number`; intended for drivers/platform code interpreting PowerPC-specific DMA windows.

Risks: assumes the caller passes a valid `dma_window` pointer and enough cells; no explicit length validation here.

Study notes: small but important OF parsing shim; the PowerPC-specific `ibm,#dma-*` precedence is the key behavior.
