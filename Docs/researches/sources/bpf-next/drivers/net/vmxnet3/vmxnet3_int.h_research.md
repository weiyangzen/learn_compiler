# Research: sources/bpf-next/drivers/net/vmxnet3/vmxnet3_int.h

Source group: `group-002715-9a12cace6b2e`
Grouped report: `Docs/researches/groups/group-002715-9a12cace6b2e_research.md`

## `sources/bpf-next/drivers/net/vmxnet3/vmxnet3_int.h`
- Purpose: internal contract header for the vmxnet3 driver. It defines queue/ring/container structs, stats structs, feature/version macros, capability constants, register access helpers, and cross-file function declarations.
- Important symbols/config: `vmxnet3_cmd_ring`, `vmxnet3_comp_ring`, `vmxnet3_tx_buf_info`, `vmxnet3_tx_queue`, `vmxnet3_rx_buf_info`, `vmxnet3_rx_queue`, `vmxnet3_adapter`, `VMXNET3_VERSION_GE_*`, `VMXNET3_MAP_*`, default/max ring sizes, XDP-related members (`page_pool`, `xdp_rxq`, `xdp_bpf_prog`), and BAR read/write macros.
- Dependencies/integration: pulls in Linux networking, PCI, DMA, page-pool, and BPF/XDP headers plus `vmxnet3_defs.h`. All `.c` files in this subset depend on its struct layout and inline helpers.
- Risks: this header effectively defines in-driver ABI between compilation units. Changes to fields like queue alignment, ring sizing, or `vmxnet3_adapter` state bits ripple widely. The version and capability macros are central to avoiding incompatible register/descriptor usage.
- Study notes: treat this as the map for the rest of the driver. The queue structs make the ownership split clear: command rings feed hardware, completion rings consume hardware state, and `buf_info` arrays close the DMA lifetime loop.
