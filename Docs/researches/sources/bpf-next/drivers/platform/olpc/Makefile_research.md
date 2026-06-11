# Research: sources/bpf-next/drivers/platform/olpc/Makefile

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/olpc/Makefile`
- Purpose: Object wiring for OLPC platform drivers.
- Key symbols/config: `olpc-ec.o` under `CONFIG_OLPC_EC`; `olpc-xo175-ec.o` under `CONFIG_OLPC_XO175_EC`.
- Integration role: mirrors the Kconfig split between generic EC logic and XO-1.75 SPI transport.
- Study notes: transport-specific code does not replace the generic core; both objects are expected together for XO-1.75.
