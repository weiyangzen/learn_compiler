# Research: sources/bpf-next/drivers/net/ethernet/cavium/thunder/nicvf_main.c

Source group: `group-002427-458f57d99f2a`
Grouped report: `Docs/researches/groups/group-002427-458f57d99f2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/nicvf_main.c`
VF-facing Thunder NIC driver entrypoint. It owns PCI probe/remove, netdev lifecycle, PF mailbox protocol, interrupt/NAPI setup, queue-count shaping, XDP/PTP/feature toggles, and high-level RX/TX completion handling.

Important symbols/configuration: `MAX_XDP_MTU` hard-gates XDP to single-buffer packets; `nicvf_send_msg_to_pf()` serializes mailbox traffic with `rx_mode_mtx`; `nicvf_handle_mbx_intr()` is the PF->VF state machine; `nicvf_open()/nicvf_stop()` orchestrate queue bring-up/teardown; `nicvf_xdp_setup()` rebuilds queue topology when a BPF program is attached; `nicvf_netdev_ops` exposes MTU/MAC/XDP/hwtstamp/rx-mode hooks.

Dependencies/integration: heavily depends on `nicvf_queues.*` for queue allocation/config and on `thunder_bgx.*` plus `cavium_ptp` for link stats/state and timestamp conversion. The file is the glue between Linux netdev/NAPI/XDP APIs and Thunder hardware plus PF-managed resources.

Risks: mailbox ACK/NACK is polled with sleeps and timeout, so PF responsiveness is a hard dependency; multi-Qset mode passes raw `struct nicvf *` values through mailbox messages, which is a strong trust assumption; XDP only works for contiguous single-buffer RX and forces MTU limits; init/cleanup paths are long and recursive because primary VFs can open/stop secondary qsets.

Study notes: trace the control flow `probe -> register_misc_interrupt -> READY mailbox -> open -> request_sqs -> register_interrupts -> init_resources`; for datapath reading, pair `nicvf_cq_intr_handler()` with `nicvf_rcv_pkt_handler()` and `nicvf_snd_pkt_handler()`.
