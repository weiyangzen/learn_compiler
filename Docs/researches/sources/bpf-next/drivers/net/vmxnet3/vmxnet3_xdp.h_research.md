# Research: sources/bpf-next/drivers/net/vmxnet3/vmxnet3_xdp.h

Source group: `group-002715-9a12cace6b2e`
Grouped report: `Docs/researches/groups/group-002715-9a12cace6b2e_research.md`

## `sources/bpf-next/drivers/net/vmxnet3/vmxnet3_xdp.h`
- Purpose: small XDP-facing header for vmxnet3. It publishes XDP entry points and frame geometry constants used by the RX/page-pool path.
- Important symbols/config: `VMXNET3_XDP_HEADROOM`, `VMXNET3_XDP_RX_TAILROOM`, `VMXNET3_XDP_RX_OFFSET`, `VMXNET3_XDP_MAX_FRSIZE`, `VMXNET3_XDP_MAX_MTU`, plus prototypes for `vmxnet3_xdp`, `vmxnet3_xdp_xmit`, `vmxnet3_process_xdp*`, `vmxnet3_pp_get_buff`, and inline `vmxnet3_xdp_enabled`.
- Dependencies/integration: depends on kernel BPF/XDP headers and `vmxnet3_int.h`. These constants shape the page-pool buffer layout used by both the main RX path and XDP conversion logic.
- Risks: the MTU/frame-size formulas are correctness-critical; changing them affects attach-time validation and whether a page can hold packet data plus metadata. `vmxnet3_xdp_enabled` uses RCU access, so callers assume standard RCU lifetime rules.
- Study notes: this file is mostly policy constants. The derived `VMXNET3_XDP_MAX_MTU` explains why XDP attach rejects oversized MTUs in `vmxnet3_xdp.c`.
