# Research: sources/bpf-next/drivers/staging/fbtft/fb_ili9320.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_ili9320.c`
ILI9320 driver that optionally reads a device code, then runs a large application-note register sequence and exposes rotation/gamma programming for a 16-bit register bus. Important functions are `read_devicecode()`, `init_display()`, `set_addr_win()`, `set_var()`, and `set_gamma()`. Risk/study point: unrecognized device IDs only emit a warning; the driver still proceeds with the fixed initialization script.
