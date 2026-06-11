# Research: sources/bpf-next/drivers/media/rc/redrat3.c

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/rc/redrat3.c`
- Purpose: USB transceiver driver for RedRat3 devices supporting raw IR receive, transmit, wideband learning, timeout control, and LED feedback.
- Important symbols: RedRat command constants (`RR3_*`), packed wire structs `redrat3_header`, `redrat3_irdata`, `redrat3_error`, and per-device `struct redrat3_dev`.
- Receive path: async USB bulk URBs accumulate RedRat packets across transfers (`redrat3_read_packet_start/continue/get_ir_data`), decode length tables and sample indices in `redrat3_process_ir_data()`, optionally emit `carrier_report`, append a trailing timeout, then call `ir_raw_event_handle()`.
- Transmit path: `redrat3_transmit_ir()` converts raw durations to RedRat length-table encoding, emits a bulk transfer, then issues `RR3_TX_SEND_SIGNAL`; carrier is set via `redrat3_set_tx_carrier()`.
- Device control: `redrat3_reset()` programs firmware parameters from module params (`length_fuzz`, `minimum_pause`, `periods_measure_carrier`); timeout is read/written through `RR3_GET_IR_PARAM`/`RR3_SET_IR_PARAM`; LED blink and learning mode use control URBs.
- Integration role: `redrat3_init_rc_dev()` registers an `RC_DRIVER_IR_RAW` device with timeout control, TX, carrier-report toggling, and the Hauppauge keymap; USB probe wires endpoints, URBs, LED class device, and detector startup.
- Risks: packet reassembly uses a single shared buffer for narrow and wide URBs, so correctness depends on device/transfer behavior; several control paths log unexpected firmware return values but keep going; TX blocks overlapping sends with `transmitting` only in software.
- Study notes: understand the RedRat wire format first: a header, a length table, and `sigdata` indices. The driver’s receive and transmit code mirror that format closely.
