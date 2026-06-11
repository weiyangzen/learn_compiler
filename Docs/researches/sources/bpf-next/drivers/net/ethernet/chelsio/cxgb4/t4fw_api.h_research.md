# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4fw_api.h

Source group: `group-002438-87dee1e001f4`
Grouped report: `Docs/researches/groups/group-002438-87dee1e001f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4fw_api.h`

Purpose: this is the wire/ABI contract between Chelsio host drivers and adapter firmware. It defines firmware return codes, work-request opcodes, command opcodes, packed command/work-request structs, and the bitfield macros used to assemble and decode those messages.

Important symbols/configuration:
- `enum fw_retval`, `enum fw_wr_opcodes`, `enum fw_cmd_opcodes`: top-level status/opcode namespaces.
- Generic headers: `struct fw_wr_hdr`, `struct fw_cmd_hdr`, plus `FW_WR_*` and `FW_CMD_*` field macros.
- Queue/filter/offload control structs: `fw_filter_wr`, `fw_filter2_wr`, `fw_iq_cmd`, `fw_eq_*_cmd`, `fw_vi_*_cmd`, `fw_port_cmd`, `fw_rss_*`, `fw_sched_cmd`.
- Offload/TLS/crypto ABI: `fw_ofld_connection_wr`, `fw_ofld_tx_data_wr`, `fw_crypto_lookaside_wr`, `fw_tlstx_data_wr`.
- Firmware image metadata: `struct fw_hdr`, `FW_HDR_FW_VER_*`, `enum fw_hdr_chip`.
- Device log ABI: `struct fw_devlog_e`, `struct fw_devlog_cmd`, `PCIE_FW_PF_DEVLOG_*`.

Dependencies:
- Linux endian and fixed-width kernel types (`__be32`, `__u8`, etc.).
- Ethernet constants like `ETH_ALEN`.
- Shared driver headers are expected to use these layouts exactly; no helper functions live here.

Integration role:
- Shared by PF/VF/common Chelsio code as the canonical firmware protocol description.
- Drives mailbox commands, queue provisioning, VI/MAC programming, link/RSS/port queries, error reporting, and firmware binary compatibility parsing.

Risks:
- ABI is extremely layout-sensitive: field order, `len16` sizing, and endian conversions must match firmware exactly.
- The file contains many overlapping bitfield namespaces; misuse of the wrong macro family is easy.
- Visible maintenance hazard: `FW_ACL_VLAN_CMD_EN_G(x)` references `S_FW_ACL_VLAN_CMD_EN_S`, which is not defined in this snippet and looks inconsistent with neighboring macros.
- Large command unions and flexible arrays (`fw_flowc_wr`) require callers to size buffers carefully.

Study notes:
- Read it in layers: generic headers -> queue/resource commands -> VI/MAC/port commands -> offload/TLS/crypto -> firmware image/devlog.
- `*_LEN16_*` fields are central: firmware sizes many messages in 16-byte units.
- `FW_PARAMS_*` and `FW_PORT_CAP32_*` are the main capability/configuration vocabularies used elsewhere.
