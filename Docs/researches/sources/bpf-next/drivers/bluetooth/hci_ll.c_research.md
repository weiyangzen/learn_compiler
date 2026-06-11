# Research: sources/bpf-next/drivers/bluetooth/hci_ll.c

Source group: `group-001075-ce328674e59c`
Grouped report: `Docs/researches/groups/group-001075-ce328674e59c_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_ll.c`
- Purpose: Texas Instruments HCILL transport, which layers TI low-power signaling on top of H4, plus optional serdev-based TI firmware download and board provisioning.
- Important symbols: `struct ll_struct` keeps HCILL state and wait queues; `send_hcill_cmd()` emits 1-byte HCILL control packets; `ll_enqueue()` diverts outbound traffic depending on sleep state; `ll_device_want_to_*` and `ll_device_woke_up()` implement the HCILL state machine; `ll_recv()` uses `h4_recv_buf()` with HCILL packet types; `ll_setup()` handles firmware, BDADDR, and baudrate for serdev devices.
- Configuration and match data: HCILL command bytes and `hcill_states_e`; OF match table for TI chips/modules; optional quirks like `broken_enhanced_setup`; NVMEM `bd-address` support.
- Dependencies: HCI UART core, serdev, TI firmware script parsing types from `ti_wilink_st.h`, optional GPIO/clock/NVMEM/OF facilities.
- Integration role: For basic transport it is an H4 extension with sleep/wake packets; for serdev it additionally resets the chip, downloads `.bts` firmware scripts, sets BDADDR, and optionally switches to operational baudrate via a TI vendor command.
- Risks: The HCILL power-state machine is lock-sensitive and packets can be stranded in `tx_wait_q` if transitions misfire. Firmware download logic interprets a binary script format inline and only handles selected action types.
- Study notes: Separate the pure protocol half from the TI serdev/bootstrap half. The receive path is simple because HCILL control bytes are treated as zero-length H4 packet types layered into the generic H4 parser.
