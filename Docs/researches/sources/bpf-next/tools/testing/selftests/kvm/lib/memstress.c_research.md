# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/memstress.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/memstress.c`
- Purpose: reusable memory-stress harness for KVM tests, creating guest memory regions, configuring vCPU access patterns, spinning worker threads, and toggling dirty logging.
- Key symbols/config: global `memstress_args`, guest entry `memstress_guest_code()`, `memstress_create_vm()`, `memstress_setup_vcpus()`, thread helpers (`memstress_start_vcpu_threads()`, `memstress_join_vcpu_threads()`), and dirty-log helpers.
- Dependencies/integration: builds on `kvm_util`, `processor`, `ucall_common`, and arch-specific `vcpu_args_set()`. It supports optional nested virtualization through weak hooks `memstress_nested_pages()` and `memstress_setup_nested()`.
- Risks/study notes: guest/host synchronization is intentionally loose; vCPU threads busy-wait for the global “all running” flag. Test behavior is highly parameterized by page size, slot count, memory backing type, random vs sequential access, and write percentage.
