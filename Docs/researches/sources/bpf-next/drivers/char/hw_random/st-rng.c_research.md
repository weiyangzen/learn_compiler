# Research: sources/bpf-next/drivers/char/hw_random/st-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/st-rng.c`
Simple STMicroelectronics RNG driver that waits for a 4-sample FIFO to fill, then drains up to 8 bytes of 16-bit samples from `ST_RNG_DATA_REG`. Integration is limited to MMIO mapping, clock enable, and `devm_hwrng_register()`, with no visible explicit hardware init sequence. Risk/study note: the status register defines bad-sequence/bad-alternance bits, but the read path only checks `FIFO_FULL`, so hardware error indications are currently ignored.
