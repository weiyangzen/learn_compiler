# Research: sources/bpf-next/include/linux/ti_wilink_st.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/ti_wilink_st.h`
- Purpose: shared transport API and internal data structures for TI WiLink combo chips sharing one serial interface across BT/FM/GPS and low-level power management.
- Important symbols: `enum proto_type`, `struct st_proto_s`, registration APIs `st_register()/st_unregister()`, transport/core state struct `st_data_s`, KIM structs and helpers, LL PM constants/states, BTS firmware-script structs, platform data `ti_st_plat_data`.
- Dependencies: skbuffs, tty, workqueues, firmware loading, platform devices, power management message types.
- Integration role: protocol drivers register channel parsers/writers with the shared transport core; KIM handles line-discipline setup and firmware download; LL code manages sleep/wakeup handshakes over the UART.
- Risks/study notes: header exposes many internal state machines (`st_state`, RX/TX states, LL sleep states), suggesting tight coupling across modules; packed BTS/HCI structs are wire/script-format sensitive; comments show significant asynchronous behavior around firmware download and PM.
