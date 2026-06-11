# Research: sources/bpf-next/drivers/char/hw_random/pseries-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/pseries-rng.c`
pSeries/VIO hwrng driver that fetches one 64-bit random value per read via the `H_RANDOM` hypervisor call and exposes it through a global static `struct hwrng`. Important integration points are the VIO device ID table (`"ibm,random-v1"`), the required `get_desired_dma()` hook returning `0` for CMO environments, and manual `hwrng_register()/unregister()` during VIO probe/remove. Risk/study note: the read path always copies 8 bytes and does not inspect `max`, so it assumes the hw_random core only calls it with a suitably sized buffer.
