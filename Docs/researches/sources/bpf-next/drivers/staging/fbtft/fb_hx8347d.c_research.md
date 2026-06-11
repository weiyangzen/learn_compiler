# Research: sources/bpf-next/drivers/staging/fbtft/fb_hx8347d.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_hx8347d.c`
HX8347D controller driver with explicit power/drive init script, address-window register writes, rotation via register `0x16`, and two 14-entry gamma curves with masking. It is a standard FBTFT integration with `regwidth = 8`. Risk/study point: `set_gamma()` intentionally becomes a no-op if every input entry is zero.
