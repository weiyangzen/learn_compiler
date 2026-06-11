# Research: sources/bpf-next/drivers/scsi/fcoe/fcoe_ctlr.c

Source group: `group-003201-844aa65d2042`
Grouped report: `Docs/researches/groups/group-003201-844aa65d2042_research.md`

## `sources/bpf-next/drivers/scsi/fcoe/fcoe_ctlr.c`
- Purpose: libfcoe controller implementation. It owns the FIP state machine, FCF discovery/selection, FIP encapsulation/decapsulation, keep-alives, VLAN discovery, pre-FIP fallback, and VN2VN discovery/login behavior.
- Important symbols/configuration: FIP state strings in `fcoe_ctlr_states[]`; lifecycle entry points `fcoe_ctlr_init()`, `fcoe_ctlr_destroy()`, `fcoe_ctlr_link_up()`, `fcoe_ctlr_link_down()`; packet builders/parsers such as `fcoe_ctlr_solicit()`, `fcoe_ctlr_encaps()`, `fcoe_ctlr_recv_adv()`, `fcoe_ctlr_recv_els()`; VN2VN-specific logic under `fcoe_ctlr_vn_*`; libfc bridge `fcoe_libfc_config()`.
- Dependencies/integration: sits between the low-level FCoE netdev driver and libfc. It calls driver-provided hooks `send`, `update_mac`, `get_src_addr`, uses libfc discovery/rport/exchange/login APIs, and optionally mirrors FCF state into sysfs through `fcoe_ctlr_device` / `fcoe_fcf_device`.
- Control-flow notes: classic fabric mode discovers FCFs from advertisements, delays selection, stores a pending FLOGI skb for later encapsulated send/retry, and sends controller/port keep-alives on timers. VN2VN mode switches libfc discovery callbacks, negotiates a port ID via probe/claim/beacon exchange, then populates remote ports directly.
- Risks/study notes: this file is concurrency-heavy, mixing `ctlr_mutex`, `ctlr_lock`, discovery mutexes, timers, RCU list walks, and workqueues. Packet parsers are strict about descriptor ordering and duplicates; subtle interoperability issues will likely live there. `fcoe_ctlr_mode_set()` changes libfc discovery wiring based on mode and assumes the lport is reset/disabled. FLOGI retry logic and `sel_fcf` replacement are worth tracing carefully because they drive fallback behavior across fabrics.
