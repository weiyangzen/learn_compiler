# Research: sources/bpf-next/net/qrtr/Makefile

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/qrtr/Makefile`
- Purpose: object composition for QRTR core and optional transports.
- Important symbols/configuration: `qrtr-y := af_qrtr.o ns.o` defines the core; optional modules are `qrtr-smd.o`, `qrtr-tun.o`, and `qrtr-mhi.o`.
- Dependencies: follows the Kconfig symbols directly.
- Integration role: documents the code split: protocol/socket core in `af_qrtr.c`, nameservice in `ns.o`, and each transport in its own module.
- Risks and study notes: `ns.o` is always part of the core when `CONFIG_QRTR` is enabled, so nameservice is not an optional runtime layer here.
