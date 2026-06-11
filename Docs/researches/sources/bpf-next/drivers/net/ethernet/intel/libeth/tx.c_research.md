# Research: sources/bpf-next/drivers/net/ethernet/intel/libeth/tx.c

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/libeth/tx.c`
Purpose: shared Tx completion glue, especially for drivers that may complete both regular and XDP SQEs.

Important symbols/configuration: null static calls `bulk` and `xsk`, `libeth_tx_complete_any`, and `libeth_attach_xdp`.

Dependencies: `net/libeth/xdp.h`, `priv.h`, static-call infrastructure.

Integration role: allows the base Tx completion path to stay generic while optionally delegating XDP buffer return logic to `libeth_xdp`.

Risks: behavior for XDP SQEs depends on whether `libeth_xdp` has registered callbacks. Without that module, XDP cleanup is intentionally not handled here.

Study notes: small file, but architecturally important because it decouples base `libeth` from optional XDP implementation.
