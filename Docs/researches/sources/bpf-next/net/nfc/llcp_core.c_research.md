# Research: sources/bpf-next/net/nfc/llcp_core.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/llcp_core.c`
- Purpose: LLCP session core for device registration, local context lifetime, SAP/service lookup, RX/TX work processing, discovery protocol handling, and link maintenance.
- Important symbols: global `llcp_devices`; local refcount helpers `nfc_llcp_local_get/put`; SAP allocation helpers; general-bytes builder/parser; RX handlers per PDU type (`recv_ui/connect/disc/cc/dm/snl/agf/hdlc`); TX worker `nfc_llcp_tx_work`; device hooks `nfc_llcp_mac_is_up/down`, `register/unregister`.
- Dependencies: Linux socket lists, workqueues, timers, NFC core link callbacks (`nfc_dep_link_down`, `nfc_tm_activated`, etc.), and command builders from `llcp_commands.c`.
- Integration role: this is the LLCP protocol engine underneath NFC socket APIs, mapping raw LLCP PDUs to socket state transitions and outbound traffic scheduling.
- Risks: lifetime management is complex because locals carry both `kref` and referenced `nfc_dev`; `nfc_llcp_general_bytes()` returns `local->gb` after `nfc_llcp_local_put(local)`, which is only safe if the local remains alive through its held device/list presence; TX behavior sends `SYMM` keepalives when queues are empty or peers are not ready; malformed AGF/SNL/TLV input is mostly handled by early return/logging without broader recovery.
- Study notes: start with `nfc_llcp_rx_skb()` dispatch and `nfc_llcp_tx_work()` to see the steady-state loop, then examine service-name/SAP resolution helpers.
