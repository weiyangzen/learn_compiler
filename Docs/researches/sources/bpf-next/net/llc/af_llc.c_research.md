# Research: sources/bpf-next/net/llc/af_llc.c

Source group: `group-004086-be5db6f48ee8`
Grouped report: `Docs/researches/groups/group-004086-be5db6f48ee8_research.md`

## `sources/bpf-next/net/llc/af_llc.c`
Implements the PF_LLC socket family for datagram/UI and stream/LLC2 operation: socket creation/release, bind/autobind, connect/listen/accept, sendmsg/recvmsg, shutdown, getname, and LLC-specific sockopts. Important symbols are `llc_ui_create`, `llc_ui_bind`, `llc_ui_connect`, `llc_ui_sendmsg`, `llc_ui_recvmsg`, `llc_ui_wait_for_*`, `llc_ui_autoport`, and module init/exit; dependencies include SAP management (`llc_sap_*`), connection engine (`llc_establish_connection`, `llc_build_and_send_*`), packet handlers, CAP_NET_RAW, and a hard restriction to `init_net`. Integration role is the userspace ABI for LLC; main risks are subtle socket-state transitions, lifetime tracking of `llc->dev`, and send/recv races around autobind and `MSG_PEEK`, which the file explicitly warns about.
