# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/liquidio_common.h

Source group: `group-002425-84b103087881`
Grouped report: `Docs/researches/groups/group-002425-84b103087881_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/liquidio_common.h`
- Purpose: shared host/firmware ABI header for LiquidIO. It defines opcode space, command enums, packet/response headers, link/queue/stat structures, and representor request/response layouts.
- Important symbols: `OPCODE_NIC*`, `union octnet_cmd`, `union octeon_rh`, `struct oct_link_info`, `struct liquidio_if_cfg_info`, `struct oct_link_stats`, `union oct_nic_if_cfg`, `struct lio_vf_rep_req/resp`, `opcode_slow_path()`.
- Configuration/protocol: establishes base driver version `1.7.2`, firmware capability bits, request status codes, checksum/LRO/VLAN/VXLAN command IDs, and multiple bitfield-heavy wire formats with explicit big-/little-endian branches.
- Dependencies: imports queue-size constants from `octeon_config.h`; consumed across TX, RX, firmware download, representor control, and console/bootloader flows.
- Integration role: this is the central protocol definition layer. `lio_vf_main.c`, `lio_vf_rep.c`, `octeon_droq.c`, and firmware-loading code all interpret hardware or firmware messages through these structs/unions.
- Risks: ABI sensitivity is high. Bitfield ordering, “must be multiple of 8” layout assumptions, manual byte swapping, and command-number reuse across firmware and host make accidental layout changes dangerous.
- Study notes: focus on `union octeon_rh`, `union octnet_cmd`, and `struct oct_link_info`; those are the main decode/encode surfaces in the visible code.
