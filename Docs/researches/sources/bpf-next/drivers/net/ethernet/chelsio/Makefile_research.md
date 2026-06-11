# Research: sources/bpf-next/drivers/net/ethernet/chelsio/Makefile

Source group: `group-002427-458f57d99f2a`
Grouped report: `Docs/researches/groups/group-002427-458f57d99f2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/Makefile`
Top-level build routing for Chelsio Ethernet drivers.

Important symbols/configuration: maps config symbols to subdirectories: `cxgb/`, `cxgb3/`, `cxgb4/`, `cxgb4vf/`, `libcxgb/`, `inline_crypto/`.

Dependencies/integration: directly mirrors the Kconfig structure; the kernel build system descends only into enabled driver families.

Risks: none in logic, but it is the build graph root for the Chelsio subtree.

Study notes: useful for quickly locating which directory implements a given `CONFIG_CHELSIO_*` option.
