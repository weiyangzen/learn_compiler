# Research: sources/bpf-next/drivers/char/nsc_gpio.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/nsc_gpio.c`
- Purpose: shared VFS helpers for National Semiconductor GPIO char drivers.
- Important symbols: `nsc_gpio_write()` parses single-character commands (`0/1/O/o/T/t/P/p/v`) to set output value or pin configuration; `nsc_gpio_read()` returns current pin state as `'0'`/`'1'`; `nsc_gpio_dump()` logs decoded config bits.
- Dependencies: works against an `nsc_gpio_ops` table supplied by hardware-specific drivers through `file->private_data`; uses `iminor()` to map device minor to GPIO index.
- Integration role: common implementation reused by `pc8736x_gpio.c` and `scx200_gpio.c`, avoiding duplicated character-device logic.
- Risks/study notes: interface is intentionally minimal and string-command based; invalid command bytes accumulate `err` and end in `-EINVAL` after partially applying prior commands, so callers can observe side effects before failure.
