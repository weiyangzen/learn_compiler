# Research: sources/bpf-next/arch/powerpc/platforms/microwatt/rng.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/microwatt/rng.c`
Purpose: enables hardware random seeding via Power ISA `DARN` on Microwatt.

Important symbols/configuration: `microwatt_get_random_darn()` executes `PPC_DARN(...,1)` and rejects `DARN_ERR`; `microwatt_rng_init()` retries up to 10 times before assigning `ppc_md.get_random_seed`.

Dependencies: `asm/archrandom.h`, `asm/cputable.h`, machine descriptor hooks.

Integration role: installs entropy support during early platform setup.

Risks: only exposes seed generation if at least one early DARN succeeds; failure is silent. Assumes DARN is implemented and conditioned mode 1 is valid.

Study notes: very small but useful example of platform code wiring a CPU instruction into generic kernel entropy hooks.
