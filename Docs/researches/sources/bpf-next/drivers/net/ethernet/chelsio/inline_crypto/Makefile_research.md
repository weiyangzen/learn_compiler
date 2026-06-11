# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/Makefile

Source group: `group-002439-1b3e1d66960f`
Grouped report: `Docs/researches/groups/group-002439-1b3e1d66960f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/Makefile`
Build dispatcher for inline crypto subdirectories.

- Uses config-driven subdir inclusion: `chtls/`, `ch_ipsec/`, and `ch_ktls/`.
- No logic beyond wiring Kconfig symbols to object directories.
- Integration role: root aggregation point for inline crypto modules under Chelsio Ethernet drivers.
- Risk is minimal; incorrect symbol/object naming would simply omit a module from the build.
- Study notes: confirms the IPsec and kTLS code here are separate modules, not built into `cxgb4vf`.
