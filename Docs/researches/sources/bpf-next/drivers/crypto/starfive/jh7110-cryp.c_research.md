# Research: sources/bpf-next/drivers/crypto/starfive/jh7110-cryp.c

Source group: `group-001249-bb7d97f4aecf`
Grouped report: `Docs/researches/groups/group-001249-bb7d97f4aecf_research.md`

## `sources/bpf-next/drivers/crypto/starfive/jh7110-cryp.c`
- Purpose: StarFive JH7110 crypto core/platform driver that probes hardware, manages clocks/reset/DMA, owns the crypto engine, and registers AES/hash/RSA algorithm families.
- Important symbols: `struct starfive_dev_list` and `starfive_cryp_find_dev()` provide a global device registry used by algorithm tfm init; `starfive_dma_init()` acquires `tx`/`rx` DMA channels; `starfive_cryp_probe()` wires resources together and registers algorithms.
- Configuration/runtime knobs: module parameter `side_chan` toggles AES side-channel mitigation and is copied into each device’s `side_chan` field.
- Dependencies: platform resources, clocks, reset controller, DMA channels, runtime crypto engine, and the separate `starfive_*_register_algs()` entry points.
- Integration role: central lifecycle manager for the StarFive driver family. Per-algorithm code does not probe hardware directly; it looks up a device from the global list populated here.
- Risks: clock enable and reset deassert calls are not checked for failure in the visible code; the device selection helper just picks the first device from the global list, so multi-device behavior is simplistic; algorithm registration unwind is manual and order-sensitive.
- Study notes: this file explains why algorithm init functions take only a tfm and still locate a device; it also shows the shared engine/DMA model across AES, hash, and RSA.
