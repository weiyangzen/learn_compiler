# Research: sources/bpf-next/drivers/net/ethernet/cavium/Makefile

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/Makefile`
- Purpose: vendor-level build dispatcher for Cavium Ethernet subdirectories.
- Important symbols: unconditional inclusion of `common/`, `thunder/`, `liquidio/`, and `octeon/` under `CONFIG_NET_VENDOR_CAVIUM`.
- Dependencies: relies on each subdirectory Makefile to further gate concrete objects.
- Integration role: ensures the vendor subtree participates in the kernel build once the vendor menu is enabled.
- Risks: build inclusion is broad; unwanted code is avoided only by lower-level `obj-$(CONFIG_...)` guards.
- Study notes: this file is only orchestration; actual driver composition is in subdirectory Makefiles.
