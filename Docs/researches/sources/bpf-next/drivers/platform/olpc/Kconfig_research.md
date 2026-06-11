# Research: sources/bpf-next/drivers/platform/olpc/Kconfig

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/olpc/Kconfig`
- Purpose: Kconfig surface for OLPC XO 1.75 embedded-controller support.
- Key symbols/config: `OLPC_EC` is an internal bool selecting `REGULATOR`; `OLPC_XO175` gates the platform menu; `OLPC_XO175_EC` is the actual tristate driver and depends on `SPI_SLAVE`, `INPUT`, `POWER_SUPPLY`.
- Dependencies: architecture gate is `ARCH_MMP || COMPILE_TEST`.
- Integration role: separates generic EC core enablement from XO-1.75 transport-specific support.
- Study notes: `OLPC_XO175_EC` selecting `OLPC_EC` explains why the generic core object is always built alongside the transport driver.
