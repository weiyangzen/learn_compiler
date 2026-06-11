# Research: sources/bpf-next/drivers/staging/fbtft/fb_seps525.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_seps525.c`
SEPS525 OLED driver with symbolic register definitions, an explicit init sequence, optional windowing guarded by `seps525_use_window`, and limited rotation support (`0` and `180` only). It depends on FBTFT and uses BGR swapping through the controller’s display-mode register. Risk/study point: `set_var()` rejects `90`/`270` with `-EINVAL`, so userspace rotation expectations differ from most other FBTFT drivers.
