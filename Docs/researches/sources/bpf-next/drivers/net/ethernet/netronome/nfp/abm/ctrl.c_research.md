# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/ctrl.c

Source group: `group-002601-3e16650c1e1a`
Grouped report: `Docs/researches/groups/group-002601-3e16650c1e1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/ctrl.c`
Purpose: Firmware/runtime control layer for ABM features: symbol discovery, queue threshold/action programming, queue/RED stats reads, and DSCP priority map mailbox updates.

Important symbols/configuration:
- Symbol name templates like `NFP_NUM_PRIOS_SYM_NAME`, `NFP_QLVL_SYM_NAME`, `NFP_QMSTAT_SYM_NAME` encode how firmware exposes per-PF ABM state through runtime symbols.
- `nfp_abm_ctrl_stat()` is the shared helper for reading queue/band stats from runtime symbols.
- `__nfp_abm_ctrl_set_q_lvl()` / `__nfp_abm_ctrl_set_q_act()` cache programmed thresholds/actions and skip redundant writes.
- `nfp_abm_ctrl_prio_map_update()` uses the `nfp_net` mailbox TLV space to push DSCP->band mappings to firmware.
- `nfp_abm_ctrl_find_addrs()` discovers firmware capabilities: RED support, number of bands/prios, action mask, runtime symbol addresses, and derived `prio_map_len` / `dscp_mask`.

Dependencies:
- NFP runtime symbol table (`nfp_rtsym_*`), mailbox helpers (`nfp_mbox_cmd`, `nfp_net_mbox_*`), NFP net config space, and ABM link/app structures.

Integration role:
- Acts as the ABM hardware abstraction boundary. Higher ABM code calls into this file instead of touching firmware symbol names or mailbox layout directly.

Risks:
- Runtime depends on exact firmware symbol names and sizes; mismatches are fatal and reported via `nfp_err()`.
- `num_bands` and `num_prios` must be powers of two and mutually sane; otherwise initialization aborts.
- Stats paths silently return `0` after logged failures in some aggregation helpers.
- Mailbox size validation is deferred to `nfp_abm_ctrl_prio_check_params()` per-link.

Study notes:
- This file reveals the real firmware contract: runtime symbols for counters/thresholds plus mailbox-based prio-map reconfiguration.
- The distinction between “prio aware” and simple mode (`nfp_abm_has_prio()`) affects both stats source and mailbox requirements.
