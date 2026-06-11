# Research: sources/bpf-next/drivers/s390/net/qeth_l2.h

Source group: `group-003163-b08e97f2bb8b`
Grouped report: `Docs/researches/groups/group-003163-b08e97f2bb8b_research.md`

## `sources/bpf-next/drivers/s390/net/qeth_l2.h`
- Purpose: declares the layer-2 public interface and the small MAC-cache structure shared inside the L2 implementation.
- Important symbols/configuration: `qeth_l2_attr_groups[]`, BridgePort helpers (`qeth_bridgeport_*`), VNIC characteristic helpers (`qeth_l2_vnicc_*`), `struct qeth_mac`, and inline `qeth_bridgeport_is_in_use()`.
- Dependencies: extends `qeth_core.h` types and constants, especially `struct qeth_card` option fields for BridgePort and VNICC state.
- Integration role: separates L2 discipline internals from common/core code and the sysfs module.
- Risks: `qeth_bridgeport_is_in_use()` treats several software flags as authoritative, so stale cached state can affect feature gating.
- Study notes: `struct qeth_mac` stores a 2-bit `disp_flag`; later code uses it as a small state machine for deferred MAC programming.
