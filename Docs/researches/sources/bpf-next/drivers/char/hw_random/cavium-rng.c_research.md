# Research: sources/bpf-next/drivers/char/hw_random/cavium-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/cavium-rng.c`
- Purpose: PF-side driver that enables ThunderX RNG hardware and exposes one SR-IOV VF for consumption by the VF driver.
- Important symbols: `THUNDERX_RNM_ENT_EN`, `THUNDERX_RNM_RNG_EN`, `pci_enable_sriov(pdev, 1)`.
- Dependencies: PCI PF device `0xa018`, SR-IOV support, MMIO BAR0.
- Integration role: Control-plane counterpart to `cavium-rng-vf.c`; it does not register an hwrng itself.
- Risks: If VF creation fails, entropy source is disabled again; only one VF is enabled; no richer error recovery or health logic here.
- Study notes: This file mainly exists to provision the VF interface, not to service reads.
