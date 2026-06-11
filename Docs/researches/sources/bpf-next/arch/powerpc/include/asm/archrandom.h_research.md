# Research: sources/bpf-next/arch/powerpc/include/asm/archrandom.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/archrandom.h`
Purpose: PowerPC arch RNG hook declarations.

Important symbols/configuration: `arch_get_random_longs()` inline stub always returns 0; `arch_get_random_seed_longs()` declared externally; optional `pnv_get_random_long()` under `CONFIG_PPC_POWERNV`.

Dependencies: Generic random subsystem consumes these architecture hooks.

Integration role: Advertises that plain architectural random-long generation is unavailable here by default, while seed generation may have platform-specific implementations.

Risks: The stub behavior means callers must fall back correctly; missing implementation of `arch_get_random_seed_longs()` elsewhere would surface at link time.

Study notes: This file intentionally leaves the fast path unimplemented.
