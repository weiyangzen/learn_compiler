# Research: sources/bpf-next/crypto/ecrdsa_defs.h

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/ecrdsa_defs.h`
- Purpose: static domain-parameter table for GOST/TC26 curves used by EC-RDSA.
- Important symbols/configuration: defines `gost_cp256a/b/c` and `gost_tc512a/b`, including generator, field prime, order, and coefficients; comments identify curve provenance and some modulus forms (`2^256 - 617`, `2^511 + 111`, etc.).
- Dependencies/integration: included by `ecrdsa.c`; curve names and limb layouts drive ECC core reduction selection in `ecc.c`.
- Risks/study notes: `cp256c_p` includes an appended Barrett precomputation value beyond the nominal prime limbs, unlike the simpler special-form primes; this explains why `ecc.c`’s generic reduction path must tolerate mod arrays larger than `ndigits`.
