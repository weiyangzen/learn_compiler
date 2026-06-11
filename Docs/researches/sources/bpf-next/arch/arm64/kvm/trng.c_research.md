# Research: sources/bpf-next/arch/arm64/kvm/trng.c

Source group: `group-000740-bb3b0e9d93d9`
Grouped report: `Docs/researches/groups/group-000740-bb3b0e9d93d9_research.md`

## `sources/bpf-next/arch/arm64/kvm/trng.c`
Implements KVM handling for the ARM SMCCC TRNG hypercall interface.

- Purpose: emulate TRNG version/features/UUID/random-data calls for guests through SMCCC.
- Important symbols/configuration: local status codes (`TRNG_SUCCESS`, `TRNG_INVALID_PARAMETER`, etc.), `TRNG_MAX_BITS64`, fixed `arm_smc_trng_uuid`, `kvm_trng_do_rnd()`, and `kvm_trng_call()`.
- Dependencies: SMCCC argument/return helpers (`smccc_get_*`, `smccc_set_retval`), kernel RNG (`get_random_long()`), bitmap helpers, and KVM vCPU context.
- Integration role: plugs into the hypercall handling path so guests can obtain entropy without direct firmware involvement.
- Risks: random bits are assembled into SMCCC return registers manually, so width/ordering mistakes would be guest-visible ABI bugs; only up to 192 bits are supported per call; feature surface is intentionally narrow.
- Study notes: simple file; the main thing to verify is return register packing for 32-bit vs 64-bit calls and the parameter bound `num_bits <= 3 * size`.
