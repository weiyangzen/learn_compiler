# Research: sources/bpf-next/drivers/net/ethernet/intel/libeth/Makefile

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/libeth/Makefile`
Purpose: build composition for `libeth` and `libeth_xdp`.

Important symbols/configuration: `libeth-y := rx.o tx.o`; `libeth_xdp-y := xdp.o xsk.o`; module objects keyed by `CONFIG_LIBETH` and `CONFIG_LIBETH_XDP`.

Dependencies: Kbuild.

Integration role: shows the layering clearly: base Rx/Tx primitives are always in `libeth`, while XDP/XSk code is split into a second module.

Risks: module split matters because `tx.c` uses static calls that are attached/detached by `libeth_xdp`.

Study notes: use this to understand why `tx.c` has null static calls and why `xdp.c` performs module init/exit attachment.
