# Research: sources/bpf-next/drivers/char/hw_random/pasemi-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/pasemi-rng.c`
PA Semi on-chip RNG driver using big-endian MMIO helpers and the hw_random `data_present`/`data_read` interface rather than the newer `read` callback. Key symbols are the control register bits selecting the RNG source and key size (`SDCRNG_CTL_SELECT_RRG_RNG`, `SDCRNG_CTL_KSZ`), plus the initialization pulse that sets then clears `SDCRNG_CTL_DR`. Risk/study note: the driver uses a global static `struct hwrng pasemi_rng` with per-probe `.priv` assignment, so it assumes only one active device instance.
