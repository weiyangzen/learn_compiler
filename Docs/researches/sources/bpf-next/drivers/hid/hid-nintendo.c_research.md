# Research: sources/bpf-next/drivers/hid/hid-nintendo.c

Source group: `group-001863-a91825a87fa8`
Grouped report: `Docs/researches/groups/group-001863-a91825a87fa8_research.md`

## `sources/bpf-next/drivers/hid/hid-nintendo.c`
- Purpose: full protocol driver for Nintendo Switch Joy-Cons, Pro Controllers, Charging Grip, and several Nintendo Switch Online controllers, with input, IMU, rumble, LEDs, and battery reporting.
- Important symbols/configuration: extensive report/subcommand constants, `struct joycon_ctlr` state machine, button-mapping tables per controller type, synchronous send path (`joycon_hid_send_sync`, waitqueue, `output_mutex`), calibration helpers, rumble queue/worker, and separate IMU input creation.
- Dependencies: HID core/raw HID I/O, input subsystem, LEDs, power_supply, IDA allocation, workqueues, waitqueues, spinlocks, and optional `CONFIG_NINTENDO_FF`.
- Integration role: probe starts HID raw I/O, initializes controller protocol state, performs USB handshake when applicable, fetches controller info/calibration over subcommands/SPI flash, enables IMU/rumble/report mode, then registers Linux input devices, LED class devices, and a battery power-supply node.
- Behavior notes: protocol replies are matched synchronously by message type and subcommand ID; controller “type” comes from device info rather than only VID/PID; IMU data is exposed as a separate input device with timestamp reconstruction heuristics; rumble uses queued periodic output reports plus frequency/amplitude encoding tables.
- Risks: command transmission reliability depends on timing heuristics (`joycon_enforce_subcmd_rate`) tied to observed input report cadence; IMU timestamping is heuristic and compensates for dropped packets based on averaged report deltas; many protocol parsers assume fixed byte layouts and sufficient report sizes; USB handshake fallback logic treats failed handshake as a likely Bluetooth-style case except for charging grip.
- Study notes: the file is easiest to follow by subsystem: transport/send-reply matching, controller identification/calibration, input parsing, rumble, LEDs/power, then probe/suspend/resume. `joycon_parse_report()` is the main runtime fan-out.
