# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_utils.c

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_utils.c`
Purpose/symbols: ATL2 firmware bootstrap/reset utilities; chooses firmware ops in `hw_atl2_utils_initfw()`, checks MCP boot completion, and drives reboot/fast-boot flow in `hw_atl2_utils_soft_reset()`.
Dependencies/integration: Connects generic hardware init to `aq_a2_fw_ops`, boot-status registers from ATL2 LLH, and version matching via `hw_atl_utils_ver_match`.
Risks/study notes: Unsupported firmware versions still fall back to `aq_a2_fw_ops` after logging an error, so compatibility is optimistic rather than enforced; dynamic firmware load is explicitly unimplemented and treated as failure if host boot is requested.
