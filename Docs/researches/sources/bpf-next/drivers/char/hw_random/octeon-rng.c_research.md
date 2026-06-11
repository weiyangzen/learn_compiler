# Research: sources/bpf-next/drivers/char/hw_random/octeon-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/octeon-rng.c`
Cavium Octeon platform hwrng driver that maps separate control/status and result registers, enables entropy/RNG bits in `cvmx_rnm_ctl_status`, and reads 32-bit output from the result CSR. Integration is straightforward: `octeon_rng_probe()` builds a per-device `struct octeon_rng`, copies in a local `struct hwrng ops`, and registers with the hw_random framework. Risk/study note: several probe failures collapse to `-ENOENT` instead of preserving the underlying error, which can hide the actual failure reason during bring-up.
