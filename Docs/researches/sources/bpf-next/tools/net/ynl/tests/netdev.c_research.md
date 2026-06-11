# Research: sources/bpf-next/tools/net/ynl/tests/netdev.c

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/netdev.c`
- Purpose: tests netdev family dump/get/notification handling, plus interoperability with `rt-link` for notification generation.
- Important symbols: `netdev_print_device()`, `veth_create()`, `veth_delete()`, `ynl_subscribe()`, `ynl_ntf_check()`, `ynl_ntf_dequeue()`, generated enum string helpers like `netdev_xdp_act_str()`.
- Dependencies: generated `netdev-user.h` and `rt-link-user.h`, `ynl.h`, `<net/if.h>`, kselftest harness.
- Integration role: validates generated notification wrappers, message parsing into embedded `obj` payloads, and multi-family interaction through a second YNL socket.
- Risks/study notes: notification receipt is timing/order sensitive; code assumes the first dequeued `rt-link` notification after `NLM_F_ECHO` corresponds to the created veth. Output code trusts some fields after only presence checks.
