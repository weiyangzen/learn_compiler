# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/s390/facility.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/s390/facility.c`
- Purpose: storage definition unit for s390 facility-detection globals.
- Key symbols: `u64 stfl_doublewords[NB_STFL_DOUBLEWORDS]` and `bool stfle_flag`.
- Integration role: provides backing storage for declarations in `facility.h`.
- Study notes/risk: no logic here; value lifecycle is entirely external.
