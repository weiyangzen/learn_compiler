# Research: sources/bpf-next/arch/powerpc/platforms/pseries/rng.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/rng.c`
- Purpose: wires the hypervisor RNG (`H_RANDOM`) into the platform random-seed hook.
- Key symbols/config: `pseries_get_random_long()` performs the hcall and returns one machine word; `pseries_rng_init()` enables it only if an `ibm,random` compatible OF node exists.
- Dependencies/integration/risk: very small integration file, depending on OF discovery and `ppc_md.get_random_seed`. Failure mode is simply “no seed available”.
