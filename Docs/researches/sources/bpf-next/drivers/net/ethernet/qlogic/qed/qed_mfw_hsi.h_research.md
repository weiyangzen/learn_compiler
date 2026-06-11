# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_mfw_hsi.h

Source group: `group-002620-81a9cdaefd4f`
Grouped report: `Docs/researches/groups/group-002620-81a9cdaefd4f_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_mfw_hsi.h`
- Purpose: firmware-host shared interface (HSI) definition for QED MFW interaction. It describes scratchpad/shared-memory layout, mailbox structures, command/response codes, link/PHY structs, port/function/global shared sections, NVM schemas, transceiver constants, DCBX/LLDP payloads, and resource-allocation ABI.
- Important symbols/configuration:
  - Shared-memory addressing: `SECTION_OFFSET()`, `QED_SECTION_SIZE()`, `SECTION_ADDR()`, `SECTION_OFFSIZE_ADDR()`, `enum public_sections`, `struct mcp_public_data`.
  - Mailbox ABI: `struct public_drv_mb`, `struct public_mfw_mb`, `union drv_union_data`, `enum drv_msg_code_enum`, `enum fw_msg_code_enum`.
  - Load negotiation: `struct load_req_stc`, `struct load_rsp_stc`, `DRV_ID_*`, `LOAD_REQ_*`, `LOAD_RSP_*`.
  - Link/transceiver/PHY: `struct eth_phy_cfg`, `struct public_port`, `LINK_STATUS_*`, `EEE_*`, `ETH_TRANSCEIVER_*`, extended-speed and FEC definitions.
  - Function/global/path state: `struct public_func`, `struct public_global`, `struct public_path`.
  - NVM and flash layout: `struct nvm_cfg1*`, `enum nvm_image_type`, `struct bist_nvm_image_att`, directory/image metadata.
  - Resource locking/allocation: `enum resource_id_enum`, `struct resource_info`, `RESOURCE_CMD_*`, `RESOURCE_OPCODE_*`.
- Dependencies/integration:
  - This header is the ABI contract consumed heavily by `qed_mcp.c`; the driver’s field extraction macros and command packing logic are almost entirely derived from these definitions.
  - It also defines binary-tooling-relevant layout for firmware scratchpad/NVM images; changes here are protocol changes, not local refactors.
- Risks:
  - ABI sensitivity is high: offsets, sizes, and bit positions must match MFW exactly.
  - Endianness is implicit in several data paths; the `.c` file compensates manually for mailbox data.
  - Many structures are shared-memory views rather than ordinary in-memory objects; accidental reinterpretation or partial-copy mistakes can cause silent protocol breakage.
  - There are multiple generations/variants encoded in one header; some fields/capabilities are present only on newer MFW/chips, so callers must gate behavior on feature bits or response codes.
- Study notes:
  - Treat this as the authoritative dictionary for every magic value in `qed_mcp.c`.
  - The fastest path is: mailbox structs and command enums first, then `public_port`/`public_func`, then NVM/resource sections as needed.
  - The `union drv_union_data` definition is especially important because it bounds mailbox payload size and explains why many `.c` helpers enforce strict payload limits.
