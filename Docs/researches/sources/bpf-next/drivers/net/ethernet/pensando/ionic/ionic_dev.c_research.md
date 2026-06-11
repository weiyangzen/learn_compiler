# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_dev.c

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_dev.c`
Purpose: low-level device control plane: watchdog/heartbeat logic, workqueue-based doorbell workaround, BAR/register setup, CMB discovery/allocation, devcmd helpers, and generic queue/CQ primitives.

Important symbols/configuration: `ionic_watchdog_cb()` periodically checks firmware heartbeat and queues deferred RX-mode/LIF-reset work; `ionic_doorbell_wa()` enables a polling workaround for certain ASIC types; `ionic_map_disc_cmb()` and `ionic_map_classic_cmb()` discover controller memory buffer layout; `ionic_dev_setup()/teardown()` map register blocks and initialize device-side state; `ionic_dev_cmd_*` helpers build 64-byte firmware commands; `ionic_get_cmb()/put_cmb()` manage shared CMB page regions; `ionic_cq_service()` and `ionic_q_post()` are core queue mechanics.

Dependencies: MMIO accessors, bitmap APIs, workqueues, timers, and many hardware-format types/macros from `ionic_if.h`/`ionic_regs.h`. It also relies on deferred-work and link-status helpers declared in unseen LIF code.

Integration role: this file is the hardware-facing substrate beneath probe, ethtool, devlink flash, and queue datapaths. Most other modules call into it for devcmd submission or queue bookkeeping.

Risks: firmware liveness tracking is stateful and concurrent, using atomic compare/exchange plus deferred work; mistakes in flag transitions could wedge reset handling. CMB discovery trusts firmware-provided layout after bounds checks but only meaningfully processes regions matching entry 0’s length. `ionic_get_cmb()` clears memory via repeated `ioremap_wc()` per page, which is expensive and failure-prone mid-allocation. `ionic_q_post()` only advances `head_idx`; producer-side space checks must happen elsewhere.

Study notes: the `static_assert`s in `ionic_dev.h` are enforced against the command/completion structs used here, so this file is a key ABI boundary. The watchdog is both health monitor and deferred-control trigger, not just a liveness log.
