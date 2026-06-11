# Research: sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_mbx.h

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_mbx.h`
- Purpose: Mailbox transport definitions and prototypes.
- Important symbols/configuration: Counter offsets (`MUCSE_MBX_FW2PF_CNT`, `MUCSE_MBX_PF2FW_CNT`, `MUCSE_MBX_FWPF_SHM`), derived control-register macros, and ownership/request bits `MUCSE_MBX_REQ`/`MUCSE_MBX_PFU`.
- Dependencies: Includes `rnpgbe.h`.
- Integration role: Shared ABI between mailbox transport and firmware-command layers.
- Risks: Minimal; semantic meaning lives in `rnpgbe_mbx.c`.
- Study notes: The macro indirection (`MUCSE_MBX_PF2FW_CTRL(mbx)`) makes board-specific offsets flow from `mucse_mbx_info`.
