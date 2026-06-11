# Research: sources/bpf-next/drivers/s390/crypto/pkey_cca.c

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/crypto/pkey_cca.c`
- Purpose: CCA-backed pkey handler module implementing identification, APQN discovery, secure/clear key generation, protected-key conversion, verification, and slowpath clear-key support.
- Important symbols: classifier hooks `is_cca_key`/`is_cca_keytype`; provider methods `cca_apqns4key`, `cca_apqns4type`, `cca_key2protkey`, `cca_gen_key`, `cca_clr2key`, `cca_verifykey`, `cca_slowpath_key2protkey`; registered through `cca_handler`.
- Dependencies: zcrypt CCA helpers (`cca_findcard2`, `cca_sec2protkey`, `cca_genseckey`, token checkers, etc.), pkey core APIs, optional AP device table for module autoloading.
- Integration role: one concrete `struct pkey_handler` implementation for CCA AES/cipher/ECC material. `pkey_base` dispatches here when the key blob or subtype matches CCA semantics.
- Risks: provider logic is tightly coupled to token formats and zcrypt hardware generation requirements; fallback APQN discovery uses wildcard `0xFFFF` semantics and loops multiple candidate APQNs; slowpath clear-key conversion transiently materializes an intermediate secure key blob.
- Study notes: this file shows the intended handler pattern for other providers: classify, locate usable APQNs, validate token format, then delegate to lower-level zcrypt routines.
