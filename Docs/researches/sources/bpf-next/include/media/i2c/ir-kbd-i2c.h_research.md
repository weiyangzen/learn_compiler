# Research: sources/bpf-next/include/media/i2c/ir-kbd-i2c.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/i2c/ir-kbd-i2c.h`
Purpose: shared state and initialization contract for I2C IR keyboard/remotes. Important symbols are `struct IR_i2c`, callback signature `get_key`, `enum ir_kbd_get_key_fn`, and `struct IR_i2c_init_data`.  
Dependencies/integration: depends on `rc-core`, I2C clients, delayed work, and mutexes; supports both receive polling and transmit settings. Risk/study note: locking comment makes TX/RX exclusion explicit, and the API allows either direct function pointers or baked-in decoder selections.
