# Research: sources/bpf-next/drivers/net/can/janz-ican3.c

Source group: `group-002356-ec1278cee5dc`
Grouped report: `Docs/researches/groups/group-002356-ec1278cee5dc_research.md`

## `sources/bpf-next/drivers/net/can/janz-ican3.c`
- Purpose: driver for the Janz MODULbus VMOD-ICAN3 interface, built around a firmware-mediated shared-memory protocol rather than direct CAN controller registers.
- Important symbols/configuration: dual-port-memory page layout constants, old/new/fast host-interface message formats (`struct ican3_msg`, `struct ican3_new_desc`, `struct ican3_fast_desc`), firmware message IDs, and `struct ican3_dev` which tracks DPM paging, firmware type, queue positions, completions, echo queue, and NAPI state.
- Dependencies: Linux CAN core plus CAN skb/error helpers, platform resources, MODULbus/Janz MFD headers, raw `ioremap`, and completions for firmware query/response synchronization.
- Integration role: `ican3_probe()` maps DPM and control windows, requests the shared IRQ, starts NAPI, performs firmware reset/startup, switches through old -> new -> fast host interfaces, and then registers the CAN netdev with sysfs attributes for termination and firmware info.
- RX/TX/error flow: control-plane messages are exchanged through old/new mailbox protocols; actual CAN frames use the fast interface descriptor rings. RX NAPI first drains control messages (`ican3_recv_msg()`/`ican3_handle_message()`), then fast CAN frames via `ican3_recv_skb()`. TX builds `ican3_fast_desc` entries and uses a private echo skb queue because hardware lacks normal TX-done signaling.
- Risks: page-windowed DPM access is globally serialized with `mod->lock`; any missed locking would corrupt cross-page reads/writes. The firmware protocol is stateful and mixed-mode, so startup failures can happen at several transition points. Echo handling is heuristic for hardware loopback (`ican3_echo_skb_matches()`), which may be fragile if firmware alters frame representation.
- Study notes: the file’s key concept is that “CAN driver” logic is split between Linux and module firmware. Understanding `ican3_startup_module()` and the three host-interface layers is more important than the netdev ops initially.
