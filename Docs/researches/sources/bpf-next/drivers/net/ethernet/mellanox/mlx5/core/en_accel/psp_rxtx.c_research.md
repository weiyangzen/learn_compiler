# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/psp_rxtx.c

Source group: `group-002559-6bc5f062f569`
Grouped report: `Docs/researches/groups/group-002559-6bc5f062f569_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/psp_rxtx.c`
- Purpose: PSP datapath helpers for TX encapsulation/state setup and RX completion handling.
- Important symbols:
  - `mlx5e_psp_set_swp()`: programs checksum/switch-parser offsets and inner protocol hints for transport/tunnel variants.
  - `mlx5e_psp_set_state()`: extracts `psp_assoc` from skb and fills `mlx5e_accel_tx_psp_state`.
  - `mlx5e_psp_handle_tx_skb()`: invokes `psp_dev_encapsulate()`, handles failure drops, and adjusts GSO TCP checksum state.
  - `mlx5e_psp_tx_build_eseg()` / `mlx5e_psp_handle_tx_wqe()`: stamp key metadata and trailer-inline length into TX WQE segments.
  - `mlx5e_psp_offload_handle_rx_skb()`: validates metadata syndrome, calls `psp_dev_rcv()`, marks skb decrypted, or drops.
- Dependencies:
  - Linux PSP stack helpers (`psp_skb_get_assoc_rcu`, `psp_dev_encapsulate`, `psp_dev_rcv`).
  - skb inner/outer header helpers, IP/TCP/UDP checksum helpers.
  - `psp_rxtx.h` metadata and state definitions.
- Integration role: this is the packet-path bridge between generic skb state and the PSP control-plane/flow-steering configuration created in `psp.c`.
- Risks:
  - TX builder contains a documented workaround that forcibly zeros SWP offsets for PSP LSO on ConnectX-7; this is hardware-specific and easy to regress.
  - RX returns `false` after successful decrypt handling and `true` on drop, so callers must honor this inverted “consumed” convention correctly.
  - `mlx5e_psp_set_swp()` branches on encapsulation format and only partially populates fields for unsupported inner layouts.
- Study notes:
  - PSP offload stores key identity in `flow_table_metadata` and trailer insertion flags in `eseg->trailer`.
  - GSO path recomputes inner TCP pseudo-header checksum after encapsulation changes packet layout.
