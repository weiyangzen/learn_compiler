# Research: sources/bpf-next/tools/testing/selftests/kvm/include/s390/facility.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/s390/facility.h`
- Purpose: facility-bit probing via STFLE, with cached global storage (`stfl_doublewords`, `stfle_flag`), bit-order inversion helper `test_bit_inv()`, and lazy initialization in `test_facility()`.
- Dependencies/integration: uses Linux bitops and inline assembly for the STFLE instruction; s390 tests can feature-gate behavior against architectural facilities. Risk/study: bit numbering is reversed relative to normal bitops, hence the explicit inversion helper; using plain `test_bit()` would be wrong.
