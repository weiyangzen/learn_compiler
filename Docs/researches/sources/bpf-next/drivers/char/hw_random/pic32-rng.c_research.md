# Research: sources/bpf-next/drivers/char/hw_random/pic32-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/pic32-rng.c`
PIC32 TRNG platform driver that enables enhanced TRNG mode in `RNGCON`, polls `RNGRCNT` until 64 bits are available, then returns an 8-byte value assembled from `RNGSEED1/2`. Integration is standard platform-driver + clock enable + hw_random registration; the main hardware contract is that the seed registers become valid only when `RNGRCNT & RCNT_MASK == 64`. Risk/study note: `pic32_rng_read()` writes a full `u64` without checking `max >= 8`, so callers rely on the hw_random framework to provide sufficient buffer space.
