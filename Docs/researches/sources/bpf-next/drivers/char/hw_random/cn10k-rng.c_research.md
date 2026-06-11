# Research: sources/bpf-next/drivers/char/hw_random/cn10k-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/cn10k-rng.c`
- Purpose: Marvell CN10K PF RNG driver with hardware health reset through SMCCC and support for older/non-extended TRNG register layouts.
- Important symbols: `cn10k_is_extended_trng_regs_supported()`, `reset_rng_health_state()` SMC, `check_rng_health()`, `cn10k_read_trng()` handling both extended and fallback registers.
- Dependencies: PCI PF device `0xA098`, Arm SMCCC, MMIO BAR0, hwrng core.
- Integration role: Direct PF hwrng provider for CN10K/CNF10K families, including silicon revision quirks.
- Risks: Health reset errors surface as hard I/O failures; fallback zero-handling reconstructs 64-bit values via repeated reads and assumes zero may indicate entropy starvation rather than valid output; no remove hook.
- Study notes: Probe resets health state proactively before registration.
