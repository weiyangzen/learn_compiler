# Research: sources/bpf-next/drivers/thunderbolt/path.c

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/path.c`
- Purpose: builds, discovers, activates, deactivates, and frees Thunderbolt path/tunnel hop chains.
- Important symbols/config:
  - Discovery helpers: `tb_path_find_dst_port()`, `tb_path_find_src_hopid()`, `tb_path_discover()`.
  - Allocation helper: `tb_path_alloc()` reserves in/out HopIDs across the route, considering dual-link and bonding behavior.
  - Lifecycle: `tb_path_activate()`, `tb_path_deactivate()`, `tb_path_free()`.
  - Internal teardown helpers also clear flow control and deallocate non-flow-controlled credits.
  - Utility queries: `tb_path_is_invalid()`, `tb_path_port_on_path()`.
- Dependencies: hop config-space ABI (`tb_regs_hop`), port HopID alloc/release helpers, NFC credit APIs, path-walking helpers/macros from `tb.h`.
- Integration role: core tunnel programming substrate used by higher-level PCIe/DP/USB/XDomain path builders.
- Risks:
  - Activation/deactivation is multi-hop and partially rollback-capable, but failures can still leave hardware in mixed state if a mid-sequence write fails or a device disappears.
  - Discovery intentionally accepts incomplete paths; callers must validate endpoints before trusting the result.
  - Flow-control clearing is generation-sensitive and only partially applied for USB4 protocol adapters.
- Study notes: understanding `tb_path_hop` fields and the reverse-order activation strategy is key; this file encodes the routing model.
