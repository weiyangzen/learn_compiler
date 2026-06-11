# Research: sources/bpf-next/drivers/char/hw_random/powernv-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/powernv-rng.c`
Very small POWER bare-metal hwrng wrapper around `pnv_get_random_long()`, filling as many machine words as fit in the supplied buffer and registering one global `powernv_hwrng`. Integration depends on the platform driver and OF match `"ibm,power-rng"`, with duplicate registration handled by translating `-EEXIST` to `-ENODEV`. Study note: entropy comes from the architecture helper, so this file is mainly framework glue rather than device-control logic.
