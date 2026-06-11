# Research: sources/bpf-next/drivers/char/hw_random/cavium-rng-vf.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/cavium-rng-vf.c`
- Purpose: Cavium/Marvell RNG virtual-function driver that exposes PF-provided entropy to guests/virtual functions and optionally checks PF health status.
- Important symbols: `check_rng_health()`, `rng_get_coprocessor_clkrate()`, `cavium_map_pf_regs()`, `cavium_rng_read()` reading 64-bit chunks from mapped result CSR.
- Dependencies: PCI VF device, optional PF CSR mapping via separate PF PCI function, Arm arch timer, CPU model detection for OcteonTx quirks.
- Integration role: Registers a VF-facing hwrng device while piggybacking on PF health telemetry when available.
- Risks: Health logic depends on timing heuristics and assumptions about CNTVCT tick rate; direct PF mapping from VF driver couples two PCI functions; no wait semantics, just immediate reads.
- Study notes: Health errors older than 10 ms are ignored as likely false positives.
