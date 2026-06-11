# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_algs.c

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_algs.c`
- Purpose: thin registration wrapper for NITROX crypto algorithms.
- Important symbols/config: `nitrox_crypto_register()` registers skciphers then AEADs with rollback on failure; `nitrox_crypto_unregister()` unregisters in reverse order.
- Integration/study notes: this is glue only, but it centralizes driver-visible algorithm lifecycle and is the entry point to inspect when tracing module bring-up.
