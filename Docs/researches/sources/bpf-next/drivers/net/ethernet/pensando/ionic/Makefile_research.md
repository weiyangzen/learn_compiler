# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/Makefile

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/Makefile`
Purpose: object list for the `ionic` kernel module.

Important symbols/configuration: `ionic-y` includes main/bus/devlink/dev/debugfs/lif/filter/ethtool/txrx/stats/fw/aux objects; `ionic-$(CONFIG_PTP_1588_CLOCK)` conditionally adds `ionic_phc.o`.

Dependencies: `CONFIG_IONIC` and optional `CONFIG_PTP_1588_CLOCK`.

Integration role: defines module composition and shows which subsystems are part of the baseline driver versus PTP-specific extension.

Risks: visible source subset is incomplete relative to the object list (`ionic_main.c`, `ionic_lif.c`, etc. are referenced but not shown), so many declarations in headers are consumed elsewhere.

Study notes: `ionic_aux.o` and `ionic_fw.o` are now part of the base module, indicating RDMA auxiliary-device support and devlink flash support are not optional features.
