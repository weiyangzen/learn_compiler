# Research: sources/bpf-next/drivers/cdx/controller/Kconfig

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/controller/Kconfig`
- Purpose: Kconfig entry for the AMD/Xilinx CDX controller implementation.
- Important configuration: `CONFIG_CDX_CONTROLLER` is `tristate`, depends on `HAS_DMA`, selects `REMOTEPROC` and `RPMSG`.
- Dependencies: this controller assumes firmware communication over remoteproc/rpmsg.
- Integration role: enables the concrete controller/transport implementation that populates the generic CDX bus.
- Risks: `select` forces rpmsg/remoteproc support when enabled; controller can be modular unlike the parent `CDX_BUS` bool.
- Study notes: this file confirms that firmware transport is not optional for this controller stack.
