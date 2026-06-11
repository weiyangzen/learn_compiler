# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_utils_fw2x.c

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_utils_fw2x.c`
Purpose/symbols: Firmware 2.x/3.x control layer for Atlantic NICs; defines MPI/RPC/mailbox register addresses, WoL message structs, EEE/flow-control bit mapping helpers, and exports `aq_fw_2x_ops`.
Dependencies/integration: Sits between generic `aq_hw_s`/`aq_fw_ops` and firmware-facing registers/mailboxes, using `aq_hw_read_reg/write_reg`, firmware download/RPC helpers, and shared settings/mbox layouts from `hw_atl_utils`.
Risks/study notes: Several paths are handshake-heavy and register-protocol-specific; `aq_fw2x_init()` overwrites `err` across three operations, `aq_fw2x_get_phy_temp()` overwrites the poll error with the download result, and many capabilities are gated by firmware version constants rather than runtime probing beyond a few bits.
