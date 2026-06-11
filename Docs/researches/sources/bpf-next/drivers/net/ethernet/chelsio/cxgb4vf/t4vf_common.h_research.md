# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/t4vf_common.h

Source group: `group-002439-1b3e1d66960f`
Grouped report: `Docs/researches/groups/group-002439-1b3e1d66960f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4vf/t4vf_common.h`
Shared VF-driver contract header: chip/version macros, adapter parameter models, link/RSS/VF resource state, mailbox helpers, and exported low-level function prototypes.

- Defines chip identity helpers (`CHELSIO_CHIP_CODE`, `CHELSIO_CHIP_VERSION`, `is_t4()`), which gate many runtime branches elsewhere.
- `link_config` is the main port-state structure: capabilities, speed, pause, FEC, autoneg, link status, and link-down reason.
- `sge_params`, `vf_resources`, `rss_params`, `adapter_params`, and `arch_specific_params` are the persistent configuration/state containers populated by firmware queries in `t4vf_hw.c`.
- Mailbox support is surfaced through `t4vf_wr_mbox_core()`, plus sleep/non-sleep wrappers `t4vf_wr_mbox()` and `t4vf_wr_mbox_ns()`.
- Exposes driver-wide services for queue register lookup, VI/port control, MAC filter programming, RSS configuration, statistics collection, and queue teardown.
- Depends on PF/common Chelsio headers `t4_hw.h` and `t4fw_api.h`, then pulls in `adapter.h`, so it is the bridge between common firmware ABI and Linux driver-private types.
- Risk area: many structures mirror firmware ABI and register layouts; any mismatch in capability width, queue-ID semantics, or endian handling would corrupt higher layers.
- Study notes: this file is the index of the VF subsystem; use it to map which state is firmware-derived versus Linux-only bookkeeping.
