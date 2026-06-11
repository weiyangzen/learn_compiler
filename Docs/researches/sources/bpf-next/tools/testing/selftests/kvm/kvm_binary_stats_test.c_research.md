# Research: sources/bpf-next/tools/testing/selftests/kvm/kvm_binary_stats_test.c

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/kvm_binary_stats_test.c`
- Purpose: validates the fd-based binary stats ABI by reading headers, IDs, descriptors, and stat data for multiple VMs/vCPUs, including duplicated stats FDs and stats FDs surviving VM teardown.
- Dependencies/integration: uses `kvm_util.h` stats helpers (`read_stats_header`, `read_stats_descriptors`, `read_stat_data`, `vm_get_stats_fd`, `vcpu_get_stats_fd`) plus kselftest plan/result reporting. The core checks enforce descriptor/data layout sanity, type/unit/base bounds, exponent rules, and readable payload sizes.
- Risks/study: this is ABI-structure validation, so offset math is the important part. There is a visible allocation bug in this snapshot: `vcpu_stats_fds = calloc(max_vm, sizeof(*vcpu_stats_fds));` is indexed by `j < max_vcpu`, so it should be sized by `max_vcpu`, not `max_vm`.
