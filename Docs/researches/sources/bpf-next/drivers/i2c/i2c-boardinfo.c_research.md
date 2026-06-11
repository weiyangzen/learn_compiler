# Research: sources/bpf-next/drivers/i2c/i2c-boardinfo.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/i2c-boardinfo.c`
- Purpose: I2C core helper for registering statically declared board devices before adapters appear.
- Important symbols/config: exported globals `__i2c_board_lock`, `__i2c_board_list`, and `__i2c_first_dynamic_bus_num`; main API `i2c_register_board_info()`.
- Dependencies: I2C core internal type `struct i2c_devinfo` from `i2c-core.h`, list/rwsem allocation helpers, and optional resource array duplication.
- Integration role: board/arch code calls `i2c_register_board_info()` early; the core later matches these declarations when adapters with the target bus number register.
- Risks: only shallow-copies `i2c_board_info` except for `resources`; embedded pointers in board info must remain valid, as noted in the function comment.
- Study notes: the function also reserves static bus numbers by advancing `__i2c_first_dynamic_bus_num`, even if `len == 0`.
