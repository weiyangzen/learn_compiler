# Research: sources/bpf-next/net/ceph/crush/hash.c

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/crush/hash.c`
- Purpose: implements CRUSH’s Jenkins-based 32-bit hash variants over 1..5 inputs plus a name helper.
- Important symbols and deps: `crush_hash32[_2.._5]()` dispatch on `CRUSH_HASH_RJENKINS1`; internal helpers compose repeated `crush_hashmix` rounds.
- Integration, risks, study notes: these hashes feed bucket selection and out-weight tests in `mapper.c`; unknown hash types return `0`, which would collapse placement randomness if misconfigured.
