# Research: sources/bpf-next/drivers/net/can/dummy_can.c

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/dummy_can.c`
A software-only dummy CAN netdevice used mainly to exercise the CAN netlink/configuration paths, including FD, XL, TDC, and PWM capability exposure. It allocates one candev, advertises broad ctrlmode support plus timing/TDC/PWM constants, prints configured timing state on open, and uses pure echo in `dummy_can_start_xmit()` instead of real hardware. Dependencies are the generic CAN device and SKB layers; it is a good study target for minimum-driver integration with `register_candev()`. Study note: this module is intentionally single-instance via the global `dummy_can` pointer.
