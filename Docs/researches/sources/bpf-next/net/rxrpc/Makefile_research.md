# Research: sources/bpf-next/net/rxrpc/Makefile

Source group: `group-004125-84f57a6f8c5a`
Grouped report: `Docs/researches/groups/group-004125-84f57a6f8c5a_research.md`

## `sources/bpf-next/net/rxrpc/Makefile`
- Purpose: build manifest for the RxRPC subsystem.
- Important symbols/configuration: `obj-$(CONFIG_AF_RXRPC) += rxrpc.o`; `rxrpc-y` lists the core object files; conditional additions for `PROC_FS`, `RXKAD`, `SYSCTL`, `RXGK`; optional `rxperf.o` when `CONFIG_RXPERF`.
- Dependencies: mirrors the Kconfig feature matrix.
- Integration role: defines the module/built-in composition for AF_RXRPC and its test service.
- Risks: none beyond ensuring config-gated objects match feature references.
- Study notes: `af_rxrpc.o` is just one unit in a larger composite object; many core behaviors live in other files not shown here.
