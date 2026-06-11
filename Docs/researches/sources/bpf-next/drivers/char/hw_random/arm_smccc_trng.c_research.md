# Research: sources/bpf-next/drivers/char/hw_random/arm_smccc_trng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/arm_smccc_trng.c`
- Purpose: Firmware-backed hwrng driver using the Arm SMCCC TRNG interface rather than direct hardware registers.
- Important symbols: `ARM_SMCCC_TRNG_RND{32,64}` selection by word size, `MAX_BITS_PER_CALL`, `copy_from_registers()` packing `a3/a2/a1`, `smccc_trng_read()` with retry-on-`NO_ENTROPY`.
- Dependencies: platform device named `smccc_trng`, Arm SMCCC 1.1 invoke API, hwrng core.
- Integration role: Presents higher-exception-level entropy sources as a normal hwrng provider, abstracting firmware transport details.
- Risks: Copy order is firmware-ABI-sensitive; repeated no-entropy responses cap out after `SMCCC_TRNG_MAX_TRIES`; no probe-time capability check is visible here.
- Study notes: Per-call payload is at most three machine words, because entropy comes back in argument registers.
