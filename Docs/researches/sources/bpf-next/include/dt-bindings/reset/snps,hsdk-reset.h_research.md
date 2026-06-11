# Research: sources/bpf-next/include/dt-bindings/reset/snps,hsdk-reset.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/snps,hsdk-reset.h`
Purpose: Synopsys HSDK reset controller indices for a handful of top-level peripherals. Important symbols are simple flat IDs like `HSDK_APB_RESET`, `HSDK_USB_RESET`, and `HSDK_EBI_RESET`. Dependencies/integration: single namespace for a small reset provider. Risks/study notes: minimal abstraction and no count macro; easy to use, but any future extension must preserve existing numbering.
