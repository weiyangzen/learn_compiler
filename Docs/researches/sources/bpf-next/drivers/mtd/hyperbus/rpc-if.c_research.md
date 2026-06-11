# Research: sources/bpf-next/drivers/mtd/hyperbus/rpc-if.c

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/hyperbus/rpc-if.c`
- Purpose: Renesas RPC-IF-based HyperFlash controller driver using the generic HyperBus framework.
- Important symbols: `rpcif_op_tmpl` predefines 8-bit DDR command/address/data bus settings; `rpcif_hb_prepare_read()/write()` derive HyperBus memory transactions from offsets; `rpcif_hb_read16()/write16()/copy_from()` provide controller ops through RPC-IF manual or direct-map transfers; probe initializes RPC-IF, enables runtime PM, maps direct-access window, chooses the first child node, and registers it as a HyperBus device.
- Dependencies: Renesas RPC-IF subsystem (`memory/renesas-rpc-if.h`), platform bus, runtime PM, HyperBus framework.
- Integration role: Alternative controller backend for the same HyperBus core, reusing direct mapping and RPC-IF transaction preparation logic.
- Risks/study notes: only read-side bulk copy is implemented in controller ops; child-node handling is minimal; remove disables RPM but does not release a retained OF child reference explicitly in this file, unlike the AM654 driver.
