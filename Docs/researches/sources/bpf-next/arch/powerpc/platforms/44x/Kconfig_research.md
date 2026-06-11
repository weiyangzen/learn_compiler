# Research: sources/bpf-next/arch/powerpc/platforms/44x/Kconfig

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/Kconfig`
Purpose: configuration matrix for 44x/47x boards, SoC feature selects, GPIO/PCI support, and a 476FPE linker erratum workaround.
Key symbols/config: board configs (`EBONY`, `CANYONLANDS`, `FSP2`, `AKEBONO`, etc.), common selects (`PPC44x_SIMPLE`, `PPC4xx_PCI_EXPRESS`, `PCI_MSI`, IBM EMAC variants), CPU configs (`440EP`, `460EX`, `476FPE`), `476FPE_ERR46`.
Dependencies/integration: drives `Makefile` object selection and broader kernel feature enablement through `select`.
Risks/study notes: many board symbols encode hidden architectural assumptions via `select`; the erratum option explicitly depends on linker support and only matters for module builds.
