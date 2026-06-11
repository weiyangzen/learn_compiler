# Research: sources/bpf-next/drivers/char/hw_random/via-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/via-rng.c`
x86 CPU RNG driver for VIA PadLock/XSTORE, enabling/configuring the on-chip RNG via `MSR_VIA_RNG` on older CPUs and using the `xstore` instruction to retrieve random bytes on demand. Integration is arch-specific rather than device-tree/platform based: module init checks `X86_FEATURE_XSTORE`, then registers a global hwrng using `data_present`/`data_read` and stores the fetched byte in `rng->priv`. Risks/study notes: the implementation is intentionally conservative at 1 byte per `xstore` for quality; also, this file logs with `PFX` but no local `#define PFX` is visible here, which is worth verifying against the build environment.
