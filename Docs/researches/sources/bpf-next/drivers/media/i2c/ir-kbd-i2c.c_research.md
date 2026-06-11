# Research: sources/bpf-next/drivers/media/i2c/ir-kbd-i2c.c

Source group: `group-002139-16082408b3e9`
Grouped report: `Docs/researches/groups/group-002139-16082408b3e9_research.md`

## `sources/bpf-next/drivers/media/i2c/ir-kbd-i2c.c`
Purpose: legacy/heterogeneous I2C IR receiver driver plus optional Zilog IR blaster TX support, built around `struct IR_i2c`, `rc-core`, and device-address heuristics in `ir_probe()`. Important symbols: per-board decoders such as `get_key_haup_common()`, `get_key_haup_xvr()`, `get_key_avermedia_cardbus()`, polling path `ir_work()/ir_key_poll()`, and Zilog TX pipeline `zilog_ir_format() -> send_data_block() -> zilog_tx()`. Dependencies: Linux I2C APIs, delayed work, mutexes, `media/rc-core.h`, and platform overrides via `struct IR_i2c_init_data`. Integration role: binds many old media boards by I2C address, registers an `rc_dev`, optionally creates a dummy TX client at `0x70`, and emits scancodes/protocols into rc-core. Risks: heavy address-based behavior, board-specific semantics like “hold”/repeat handling, TX encoding limits (few pulse/space slots, length caps), and lifetime complexity around unregister/free on `-ENODEV` or remove paths. Study notes: trace `ir_probe()` first, then `get_key_*` decode differences, then Zilog `code_block` encoding and polling/locking interactions.
