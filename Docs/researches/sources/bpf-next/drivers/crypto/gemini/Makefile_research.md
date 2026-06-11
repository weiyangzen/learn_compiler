# Research: sources/bpf-next/drivers/crypto/gemini/Makefile

Source group: `group-001233-702daade05e1`
Grouped report: `Docs/researches/groups/group-001233-702daade05e1_research.md`

## `sources/bpf-next/drivers/crypto/gemini/Makefile`
Build glue for the Gemini SL3516 crypto driver: `CONFIG_CRYPTO_DEV_SL3516` produces `sl3516-ce.o` from `sl3516-ce-core.o`, `sl3516-ce-cipher.o`, and `sl3516-ce-rng.o`. Its integration role is only Kbuild composition, but it shows the driver is split into core, cipher offload, and RNG pieces. Study note: there are no algorithm-specific config knobs here beyond the single top-level symbol.
