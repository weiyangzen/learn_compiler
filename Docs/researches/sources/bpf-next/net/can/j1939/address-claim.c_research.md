# Research: sources/bpf-next/net/can/j1939/address-claim.c

Source group: `group-004042-c7f63514cc86`
Grouped report: `Docs/researches/groups/group-004042-c7f63514cc86_research.md`

## `sources/bpf-next/net/can/j1939/address-claim.c`
- Purpose: J1939 address-claim handling. It validates outgoing claim traffic, tracks observed NAME<->SA ownership from bus traffic, and annotates received packets with resolved source/destination names.
- Important symbols: `j1939_skb_to_name()` decodes 64-bit NAME from payload; `j1939_ac_msg_is_request()` recognizes requests for PGN `J1939_PGN_ADDRESS_CLAIMED`; `j1939_ac_fixup()` resolves source/destination names to addresses before send; `j1939_ac_process()` updates ECU mapping state on receive.
- Integration role: called from `main.c` receive path before transport/simple/socket delivery, and from `j1939_send_one()` before CAN ID formation. It bridges packet metadata in `j1939_sk_buff_cb` with the ECU cache in `j1939_priv`.
- Address-claim semantics: outgoing claims must be 8 bytes, NAME-consistent, unicast SA, and broadcast destination. Incoming claims trigger 250 ms delayed address commitment via ECU timers; contention is resolved by comparing NAME values and unmapping losers.
- Dependencies: uses ECU helpers from `bus.c` (`j1939_ecu_get_by_*`, `j1939_ecu_unmap*`, timer helpers) and protocol constants from `j1939-priv.h`.
- Risks/study notes: most correctness depends on lock-protected ECU lifetime rules described in comments. Logic intentionally treats bus echo as authoritative ordering, so sent claims are processed only when they come back through RX.
