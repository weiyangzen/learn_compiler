# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cpumask_common.h

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cpumask_common.h`
Purpose: shared cpumask-kfunc test support defining kptr storage, map plumbing, and allocation helpers. Key symbols are global `err`, private global `global_mask`, map `__cpumask_map`, many `__ksym __weak` cpumask/RCU declarations, plus helpers `cast()`, `create_cpumask()`, `cpumask_map_value_lookup()`, `cpumask_map_insert()`; integration is central to success/failure cpumask tests, and risks are refcount correctness, RCU discipline, and dependence on BTF field-count limit constant `CPUMASK_KPTR_FIELDS_MAX`.
