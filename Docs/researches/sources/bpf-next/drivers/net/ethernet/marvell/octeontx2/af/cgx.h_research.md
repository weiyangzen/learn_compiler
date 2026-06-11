# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cgx.h

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cgx.h`
- Purpose: CGX public header exposing register offsets/bitfields, LMAC type enums, event callback ABI, and exported CGX service APIs used by the wider RVU stack.
- Important symbols: CSR macros (`CGXX_CMRX_CFG`, `CGXX_SMUX_*`, `CGX_COMMAND_REG`, `CGX_EVENT_REG`, reset bits, DMAC filter bits), `enum LMAC_TYPE`, `struct cgx_link_event`, `struct cgx_event_cb`, and many external helper declarations.
- Dependencies/integration/risk: includes `mbox.h`, `cgx_fw_if.h`, and `rpm.h`, so it sits at the interface between firmware protocol, MAC register programming, and AF consumers. Study note: many register macros depend on a visible `mac_ops` identifier in calling scope, which is convenient but easy to misuse.
