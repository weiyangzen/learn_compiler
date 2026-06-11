# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_main.h

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_main.h`
- Purpose: shared PF-level declarations and the main `struct nfp_pf` definition used across the driver.
- Important symbols/config: `struct nfp_pf` aggregates PCI/CPP/app handles, mapped BAR areas, mailbox/rtsym state, firmware/debug info, vNIC/port lists, workqueue, shared-buffer state, and SR-IOV counters; function prototypes expose probe-time services, mailbox helpers, dump/shared-buffer/devlink registration, and speed conversion helpers.
- Integration/risk notes: this header is the central ownership map for PF-scoped state. For study, track which fields are mutable only under the devlink instance lock, as called out in the struct comment.
