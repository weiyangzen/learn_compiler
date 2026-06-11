# Research: sources/bpf-next/drivers/char/hw_random/timeriomem-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/timeriomem-rng.c`
Generic “periodic MMIO random word” driver for devices that expose a new 32-bit random value at a fixed cadence, implemented with an hrtimer plus completion to model data availability. Important configuration comes from platform data or OF properties `period` and optional `quality`; `timeriomem_rng_read()` blocks on `completion`, reads a `u32`, and rearms the timer to gate the next consumer until a new word should exist. Risk/study note: the code assumes 32-bit reads and does not guard against `max < sizeof(u32)`, so sub-word buffer sizes are unsafe.
