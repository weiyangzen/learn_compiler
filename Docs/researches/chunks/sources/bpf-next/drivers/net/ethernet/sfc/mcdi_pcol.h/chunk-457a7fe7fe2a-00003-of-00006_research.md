## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h`

Partial view of a generated protocol header defining Solarflare/Xilinx SFC MCDI firmware ABI constants. It maps command IDs, request/response message lengths, byte offsets, bit positions, field widths, and enum values used by driver code to construct mailbox commands and parse firmware responses.

Important visible areas:

- NVRAM/licensing structures: partition type constants for bundle, SUC, SoC, bootloader, recovery/FPT, plus `LICENSED_APP_ID_*` and `LICENSED_V3_FEATURES_*` bitmasks for gated firmware features such as PTP, Onload, timestamps, sniffing, PIO, cut-through, and timer support.
- Queue lifecycle commands:
  - `MC_CMD_INIT_EVQ` / V2 / V3 configure event queues, DMA backing pages, timers, interrupt targets, event merging, low-latency/throughput/autoselected flag modes, and per-queue RX/TX merge timeouts.
  - `MC_CMD_INIT_RXQ` legacy through V5 define receive queue setup, DMA modes, packed stream/equal-stride super-buffer parameters, snapshot mode, event suppression, QDMA buffer size, and RX prefix selection.
  - `MC_CMD_INIT_TXQ` legacy/extended define transmit queue setup, checksum offload controls, timestamping, pacing bypass, TSOv2, CTPIO, descriptor proxying, absolute target EVQ, and QBB flow-control flags.
  - `MC_CMD_FINI_EVQ/RXQ/TXQ` tear down queues by instance.
- Filtering/parser commands:
  - `MC_CMD_FILTER_OP` base, EXT, and V3 define filter insert/remove/subscribe/replace operations, match fields, RX destination/mode/context, TX destination, MAC/VLAN/IP/port criteria, VXLAN/NVGRE/Geneve VNI/VSID handling, inner-frame match fields, and EF100/DPDK match action flags/marks.
  - `MC_CMD_GET_PARSER_DISP_INFO` reports supported filter match combinations, restrictions, security-rule metadata, supported VNIC encapsulation matches, and supported encapsulation types.
- VI/SR-IOV/PIO/TLP commands:
  - `MC_CMD_ALLOC_VIS`, `FREE_VIS`, `GET_PORT_ASSIGNMENT`, `GET_SRIOV_CFG`.
  - `ALLOC_PIOBUF` / `FREE_PIOBUF` use `SRIOV_CTG_ONLOAD`.
  - `GET/SET_VI_TLP_PROCESSING` expose PCIe TLP steering/order bits including TPH tags, relaxed ordering, ID-based ordering, no-snoop, and sync-data relaxed ordering.
- Capability discovery:
  - `MC_CMD_GET_CAPABILITIES` and V2-V5 responses expose feature flags, datapath firmware IDs, RX/TX parser/dispatcher firmware versions, hardware/licensed capabilities, TSO, CTPIO, event cut-through, filter action support, equal-stride support, VI window mode, PIO buffer counts, descriptor cache sizes, VF/PF assignment arrays, and MAC stats count.

Dependencies and integration role: this header is an ABI contract between kernel driver code and NIC firmware. It likely feeds generic MCDI packing/unpacking helpers elsewhere, which depend on these `_OFST`, `_LEN`, `_LBN`, `_WIDTH`, `_LEN(num)`, and `_NUM(len)` macros staying byte-for-byte compatible with firmware. The visible privilege category macros (`SRIOV_CTG_GENERAL`, `ADMIN`, `ONLOAD`) classify which functions may issue commands.

Risks: most structures are versioned by appending fields, so callers must check response lengths before reading newer fields. Several fields are unions or aliases, such as EVQ target interrupt vs target EVQ, recovery map vs FPT, equal-stride packed-stream deprecated names, and match action flags overlapping deprecated match action encoding. Incorrect DMA address counts, queue instance ownership, or unsupported firmware variants can cause firmware command failure or subtle datapath breakage. Network-order fields are explicitly mixed with little-endian MCDI scalar fields, so packing code must not treat all fields uniformly.

Study notes: read this as data layout, not executable logic. Track command evolution by comparing legacy, EXT, and Vn variants; later variants generally preserve earlier offsets and append new fields. For driver work, capability bits should gate optional queue/filter features before selecting newer request formats. For ABI work, avoid renumbering or resizing constants; additions should normally append fields and introduce a new message variant.
