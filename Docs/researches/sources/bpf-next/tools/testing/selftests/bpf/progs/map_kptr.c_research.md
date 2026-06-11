# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/map_kptr.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/map_kptr.c`
Purpose: main positive suite for `__kptr` and `__kptr_untrusted` in plain maps, local storage, and map-in-map. It defines many map types over `struct map_value`, exercises direct load/store class transitions, `bpf_kptr_xchg`, trusted vs RCU vs untrusted access, and explicit refcount tracking through `test_map_kptr_ref*` and task-storage variants. Study note: this is the reference file for how map-held kptrs are expected to behave across storage classes.
