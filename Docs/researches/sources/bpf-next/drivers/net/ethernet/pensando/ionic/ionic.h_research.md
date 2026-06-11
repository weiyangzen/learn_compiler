# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic.h

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic.h`
Purpose: top-level shared driver header for the ionic device instance and cross-module APIs.

Important symbols/configuration: `struct ionic` owns PCI/device handles, devlink port, embedded `ionic_dev`, workqueue, LIF pointer, queue-count limits, interrupt bitmap/affinity masks, SR-IOV VF state, and watchdog timer. `struct ionic_vf` stores per-VF admin state plus DMA-mapped stats. Macros define driver names, PCI IDs, command timeout, and PHC constants.

Dependencies: includes `ionic_if.h`, `ionic_dev.h`, and `ionic_devlink.h`; relies on types from PCI, devlink, DMA, timers, and workqueues.

Integration role: central state carrier passed across PCI bus, devlink, LIF, devcmd, FW, and auxbus code.

Risks: locking is distributed (`dev_cmd_lock`, `vf_op_lock`), so correctness depends on external callers respecting ownership. Only one `lif` pointer is stored here, so multi-LIF device support is not visible in this subset despite `ident.dev.nlifs` existing.

Study notes: `ionic_adminq_*`, `ionic_dev_cmd_*`, and setup/reset helpers form the driver’s internal control-plane API surface; these prototypes are the map for tracing initialization flow across files.
