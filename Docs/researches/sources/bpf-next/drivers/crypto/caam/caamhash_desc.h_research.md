# Research: sources/bpf-next/drivers/crypto/caam/caamhash_desc.h

Source group: `group-001226-5845ef9fe6b3`
Grouped report: `Docs/researches/groups/group-001226-5845ef9fe6b3_research.md`

## `sources/bpf-next/drivers/crypto/caam/caamhash_desc.h`
Purpose: Small companion header defining descriptor sizing helpers and prototypes for hash descriptor builders.

- Important symbols/configuration:
  - `DESC_AHASH_*_LEN` macros give byte budgets for update/update-first/final/digest shared descriptors.
  - `is_xcbc_aes()` is an inline classifier used by descriptor/build logic.
  - Prototypes expose `cnstr_shdsc_ahash()` and `cnstr_shdsc_sk_hash()`.

- Integration role:
  - Shared by both CAAM hash implementations; it centralizes size assumptions that upstream allocation logic depends on.

- Risks/study notes:
  - These constants are effectively part of the internal ABI between descriptor construction and descriptor-buffer allocation; mismatches would surface as buffer overruns or truncated descriptors.
