# Research: sources/bpf-next/tools/testing/selftests/futex/functional/futex_numa_mpol.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_numa_mpol.c`
Purpose: harnessed tests for futex2 NUMA and MPOL-related behavior, including alignment and memory-boundary faults.

Important symbols/configuration: spawns `MAX_THREADS` waiters on a `struct futex32_numa`; `__test_futex()` repeatedly calls `futex2_wake`; tests cover regular operation, misalignment (`EINVAL`), inaccessible memory (`EFAULT`), RO/no-access mappings, and optional mempolicy/home-node checks with `FUTEX2_MPOL`.

Dependencies: futex2 headers, kselftest harness, optional libnuma and `mbind`/`numa_set_mempolicy_home_node`.

Integration role: ABI-focused NUMA validation for futex2 wake semantics and argument checking.

Risks: MPOL section is marked “Does not work as expected” and is best treated as provisional coverage. Pointer arithmetic on `void *` for `mprotect` ranges assumes GNU C extensions.

Study notes: unlike `futex_numa.c`, this file is structured as a real kselftest with explicit negative tests.
