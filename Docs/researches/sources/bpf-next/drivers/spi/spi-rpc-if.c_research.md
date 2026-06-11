# Research: sources/bpf-next/drivers/spi/spi-rpc-if.c

Source group: `group-003309-ca3047f89a7a`
Grouped report: `Docs/researches/groups/group-003309-ca3047f89a7a_research.md`

## `sources/bpf-next/drivers/spi/spi-rpc-if.c`

- Purpose: thin SPI-mem wrapper around the Renesas RPC-IF memory controller infrastructure, supporting manual ops plus direct-mapped reads/writes where hardware permits.
- Important symbols/configuration: translation helper `rpcif_spi_mem_prepare()`, op capability check `rpcif_spi_mem_supports_op()`, dirmap hooks in `rpcif_spi_mem_ops`.
- Core flow: convert `spi_mem_op` into `struct rpcif_op`, call shared RPC-IF helpers (`rpcif_prepare`, `rpcif_manual_xfer`, `rpcif_dirmap_read`, `xspi_dirmap_write`).
- Dependencies/integration: relies heavily on `<memory/renesas-rpc-if.h>` shared backend; SPI controller is created as a child wrapper using the parent device’s OF node and PM domain.
- Integration role: exposes the shared RPC-IF block as a single-chipselect SPI memory controller with half-duplex semantics and quad capabilities.
- Risks: strict width/address limits are hardcoded (`<= 4` bus width, `<= 4` address bytes); direct-mapped write is refused unless `rpc->xspi` is true; resume path ignores `rpcif_hw_init()` return value.
- Study notes: most substantive logic lives in the shared RPC-IF backend, not this file; this file’s main value is the SPI-mem API translation and feature gating.
