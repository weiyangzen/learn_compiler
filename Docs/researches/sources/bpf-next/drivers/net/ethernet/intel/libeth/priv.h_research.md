# Research: sources/bpf-next/drivers/net/ethernet/intel/libeth/priv.h

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/libeth/priv.h`
Purpose: private internal interface between `libeth` base code and optional `libeth_xdp` helpers.

Important symbols/configuration: `struct libeth_xdp_ops`, `libeth_attach_xdp`, `libeth_detach_xdp`, `libeth_xsk_tx_return_bulk`, `libeth_xsk_prog_exception`, and exported slow-path XSk metadata ops `libeth_xsktmo_slow`.

Dependencies: Linux types plus forward declarations for XDP/XSk-related types.

Integration role: lets `libeth` base code install XDP-specific callbacks at runtime without a hard link-time dependency.

Risks: callback registration is global process-wide state via static-call targets. Ordering between module load/unload and users of those calls matters.

Study notes: this header explains the design in `tx.c`: base module stays usable even when `libeth_xdp` is absent.
