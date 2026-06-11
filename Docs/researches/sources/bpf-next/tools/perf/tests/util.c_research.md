# Research: sources/bpf-next/tools/perf/tests/util.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/tests/util.c`
Purpose: bundles utility tests for `strreplace_chars` and the local BLAKE2s implementation used by perf. Important symbols are `test_strreplace`, `test_blake2s`, `MAX_DATA_LEN`, `HASH_LEN`, and the fixed `expected_hash_of_hashes`; dependencies include `util/blake2s.h` and libc string/memory routines. Risk/study notes: the BLAKE2s test is stronger than a single vector because it checks split-update consistency and an aggregate hash-of-hashes, but it is still scoped to the 20-byte digest size perf currently uses.
