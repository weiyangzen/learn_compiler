# Research: sources/bpf-next/drivers/char/hw_random/nomadik-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/nomadik-rng.c`
Minimal AMBA-based hwrng driver for ST-Ericsson Nomadik: it enables the RNG clock, maps the device, and exposes a `read` callback that returns the lower 16 bits from a 32-bit register at offset `+8`. Important details are the global `static struct hwrng nmk_rng`, the comment that there is assumed to be at most one RNG per machine, and the one-shot read policy that ignores `wait` because a second read only incurs a tiny hardware delay. Risk/study note: the global hwrng instance and global `.priv` state are not multi-instance-friendly if that assumption ever stops holding.
