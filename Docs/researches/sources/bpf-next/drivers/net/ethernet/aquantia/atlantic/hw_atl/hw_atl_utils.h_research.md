# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_utils.h

Source group: `group-002393-d1a6661e5084`
Grouped report: `Docs/researches/groups/group-002393-d1a6661e5084_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_utils.h`
- **Purpose:** shared ABI/header for Atlantic hardware utilities. It defines ring descriptor layouts, firmware mailbox/RPC payloads, capability/control enums, RX filter programming structs, and the public utility function prototypes/firmware-op externs.
- **Important symbols/config:** packed descriptor structs (`hw_atl_txd_s`, `hw_atl_txc_s`, `hw_atl_rxd_s`, `hw_atl_rxd_wb_s`, `hw_atl_rxd_hwts_wb_s`), firmware mailbox containers (`hw_atl_utils_mbox_header`, `hw_atl_utils_mbox`, `hw_atl_utils_fw_rpc`), settings/offload/PTP/macsec request structs, RX filter control flags (`HW_ATL_RX_ENABLE_*`), firmware state enum (`MPI_*`), rate/capability enums for FW2.x, and `aq_fw_1x_ops` / `aq_fw_2x_ops`.
- **Dependencies/integration:** this is the ABI contract consumed by driver code, firmware RPC code, and descriptor/ring handling. The header visibly relies on kernel types/macros such as `u*`, `bool`, `ETH_ALEN`, `BIT`, `__le16`, and `__packed`, plus forward declarations for the broader driver objects.
- **Risks:** heavy `__packed` usage means field layout is intentionally rigid and any change is ABI-sensitive. The union+bitfield form in `drv_msg_enable_wakeup` is especially sensitive to compiler/endianness assumptions. Several prototypes declared here (`hw_atl_utils_mpi_set`, `hw_atl_utils_hw_set_power`, `hw_atl_utils_hw_deinit`, `hw_atl_utils_fw_set_wol`) are not implemented in the visible `hw_atl_utils.c`, so this header’s full contract extends beyond the prompt or has drift.
- **Study notes:** the enums are not generic labels; many correspond directly to firmware bit positions or message IDs. The L3/L4 filter structs plus `HW_ATL_RX_*` control bits are the key bridge between high-level filter policy and the low-level LLH register writers.
