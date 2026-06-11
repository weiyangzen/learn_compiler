# Research: sources/bpf-next/drivers/net/ethernet/intel/libeth/Kconfig

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/libeth/Kconfig`
Purpose: Kconfig entries for Intel’s common Ethernet library modules.

Important symbols/configuration: `CONFIG_LIBETH` builds shared Rx/Tx routines and selects `PAGE_POOL`; `CONFIG_LIBETH_XDP` builds XDP/XSk helpers and selects `LIBETH`.

Dependencies: kernel Kconfig system; `LIBETH_XDP` depends on `LIBETH` by selection.

Integration role: enables reusable infrastructure for multiple Intel drivers instead of per-driver copies of page-pool/XDP support.

Risks: library is build-gated only; no runtime policy here. `if COMPILE_TEST` means visibility differs outside test builds.

Study notes: combine with the `Makefile` to see module boundaries: base library vs XDP extension.
