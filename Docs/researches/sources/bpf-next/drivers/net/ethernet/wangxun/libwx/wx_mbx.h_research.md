# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_mbx.h

Source group: `group-002673-b727bccfbb02`
Grouped report: `Docs/researches/groups/group-002673-b727bccfbb02_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_mbx.h`
Purpose: mailbox register definitions, PF/VF message constants, API revision enums, and public prototypes for the SR-IOV mailbox helpers.

Important symbols/configuration:
- Register layout/macros for PF and VF mailbox windows: `WX_PXMAILBOX`, `WX_VXMAILBOX`, `WX_PXMBMEM`, `WX_VXMBMEM`, `WX_MBVFICR`, `WX_VFLRE`.
- Message flags and API metadata: `WX_VT_MSGTYPE_*`, `WX_VT_MSGINFO_*`, `enum wx_pfvf_api_rev`.
- VF command opcodes such as `WX_VF_RESET`, `WX_VF_SET_MAC_ADDR`, `WX_VF_GET_QUEUES`, `WX_VF_GET_RETA`, `WX_VF_GET_RSS_KEY`, `WX_VF_GET_LINK_STATE`.
- Exposes both PF-side and VF-side mailbox function prototypes.

Dependencies:
- Shared with `wx_mbx.c` and any higher-level PF/VF control logic.

Integration role:
- Defines the ABI between PF and VF halves of the driver, at least at transport/opcode level.

Risks:
- Opcode list is only the contract surface; validation/policy are elsewhere.
- `WX_VXMAILBOX_SIZE` being 15 means callers must be disciplined about message packing.

Study notes:
- This header is the best concise reference for what VF control operations exist in the visible subset.
