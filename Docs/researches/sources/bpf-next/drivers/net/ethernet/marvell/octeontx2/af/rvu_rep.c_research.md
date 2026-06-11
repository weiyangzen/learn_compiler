# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_rep.c

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_rep.c`
- Purpose: AF-side representor support for RVU eswitch mode. It builds representor-specific mailbox messages, installs VLAN-based MCAM steering rules, relays representor events upward, and exposes representor stats/state handlers.
- Important symbols: `rvu_rep_up_notify()` sends `rep_event` notifications over AF→PF “up” mailbox; `rvu_mbox_handler_rep_event_notify()` queues incoming rep events into `rep_evtq`; `rvu_rep_install_rx_rule()`/`rvu_rep_install_tx_rule()` program VLAN-tag-based NPC rules; `rvu_rep_install_mcam_rules()` walks CGX-mapped PFs/VFs and allocates two RX + two TX rules per endpoint.
- Dependencies: strong coupling to AF mailbox helpers (`otx2_mbox_alloc_msg_*`, `otx2_mbox_msg_send_up`, `otx2_mbox_wait_for_rsp`), PF/VF lookup helpers (`rvu_get_pfvf`, `rvu_get_pf`, `rvu_make_pcifunc`), NIX/NPC mailbox handlers, and register/mask definitions from `rvu_reg.h`/`rvu_struct.h`.
- Integration role: this is the AF-side rule/control plane for representor mode. `rvu_switch.c` chooses between classic LBK switching and this representor path based on `rvu->rep_mode`.
- Risks: `rvu_rep_get_vlan_id()` returns `0` for both “not found” and the first representor, so missing mappings collapse onto VLAN 0. `rvu_rep_rx_vlan_cfg()` return value is ignored inside `rvu_rep_install_rx_rule()`. `rvu_rep_wq_handler()` ignores failures from `rvu_rep_up_notify()`. Workqueue allocation happens here, but teardown is not visible in this subset and must exist elsewhere to avoid leaks.
- Study notes: the `rte` boolean flips traffic direction. One pass steers traffic from representee to representor using a tagged LBK path; the other pass restores traffic back to the actual PF/VF by matching the same tag.
