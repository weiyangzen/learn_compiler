# Research: sources/bpf-next/tools/testing/selftests/kvm/include/numaif.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/numaif.h`
- Purpose: selftest wrappers for NUMA syscalls (`get_mempolicy`, `set_mempolicy`, `mbind`, `move_pages`, etc.) plus helpers to detect NUMA support and max node count via `/sys/devices/system/node`.
- Dependencies/integration: generated through `KVM_SYSCALL_DEFINE`; tests can probe NUMA capabilities without linking libnuma. Risk/study: `is_numa_available()` treats `EPERM` as “NUMA exists but current process lacks privilege,” which is correct for capability probing but not equivalent to “usable for this test.”
