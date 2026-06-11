# Research: sources/bpf-next/drivers/usb/typec/tipd/core.c

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/tipd/core.c`
- **Purpose:** Main I2C driver for TI TPS6598x-family USB-PD controllers, with variant hooks for generic TPS6598x, TI TPS25750, and Apple CD321x. It owns probe/remove, firmware patching, interrupt/poll handling, Type-C/USB role updates, and power-supply exposure.
- **Important symbols:** `struct tipd_data` is the per-variant vtable; `struct tps6598x` is the common runtime state; `struct cd321x` extends it with DP/TBT/USB4 mux state and debounced update work. Core command/data helpers are `tps6598x_block_read/write()`, `tps6598x_exec_cmd_tmo()`, `tps6598x_connect()/disconnect()`, and variant IRQ handlers.
- **Dependencies:** Linux I2C/regmap, GPIO reset, firmware loader, power-supply, USB role switch, Type-C core, altmode/mux APIs, and tracepoints from `trace.h`. Register/bit decoding comes from `tps6598x.h`.
- **Integration role:** Bridges low-level controller registers and 4CC commands into Type-C subsystem objects: ports, partners, PD identity, power roles, data roles, mux state, and optional firmware patch download during init/resume.
- **Risks:** Several paths are subtle. `tps6598x_interrupt()` reads `INT_EVENT1` twice back-to-back before using the second result. `tps6598x_disconnect()` tests `!IS_ERR(tps->partner)` rather than `tps->partner`, so NULL-safety depends on `typec_unregister_partner()`. `cd321x_update_work()` computes `new_role` from `tps->data_status` instead of copied `st.data_status`, which looks like a stale-state hazard during debounced updates.
- **Study notes:** Compare the three variant tables at the bottom first; they explain most conditionals. Then follow `probe -> check_mode/init -> register_port -> initial connect -> irq_handler` as the main lifecycle. For firmware support, the TPS25750 path (`PBMs/PBMc`) and generic patch path (`PTCs/PTCd/PTCc`) are separate mechanisms.
