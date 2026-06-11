# Research: sources/bpf-next/drivers/staging/fbtft/fb_ssd1289.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_ssd1289.c`
SSD1289 driver with a classic hard-coded init sequence, rotation handling via register `0x11`, and two 10-entry gamma curves. It exposes a `reg11` module parameter and avoids touching register `11h` in `set_var()` unless the active init hook is the built-in `init_display()`. That guard is a notable integration detail if the core or board code swaps initialization behavior.
