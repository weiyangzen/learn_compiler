# Research: sources/bpf-next/drivers/net/ethernet/Makefile

Source group: `group-002380-da7b47af8ae8`
Grouped report: `Docs/researches/groups/group-002380-da7b47af8ae8_research.md`

## `sources/bpf-next/drivers/net/ethernet/Makefile`
- Purpose: top-level build routing for Ethernet drivers.
- Important symbols/config: `obj-$(CONFIG_NET_VENDOR_8390) += 8390/`, `obj-$(CONFIG_NET_VENDOR_ACTIONS) += actions/`, plus many other vendor directories; standalone objects like `ec_bhf.o`, `jme.o`, `korina.o`, `ethoc.o`, `oa_tc6.o`.
- Dependencies: Kconfig symbols decide whether directories or objects enter the build.
- Integration role: this is the build-system entry point that makes the 8390 and Actions subtrees compile when their config symbols are enabled.
- Risks: no runtime logic; only build reachability and symbol naming consistency matter.
- Study notes: for this work item, the critical lines are the ones pulling in `8390/` and `actions/`.
