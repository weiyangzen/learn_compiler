# Research: sources/bpf-next/tools/testing/selftests/mm/hmm-tests.c

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/hmm-tests.c`
- Purpose: broad selftest harness for HMM/device-mirror behavior: device reads/writes, migration to/from device-private or device-coherent memory, snapshots, exclusivity, CoW, fork, huge pages, and benchmarks.
- Important symbols/config: fixtures `hmm` and `hmm2` select one or two emulated devices; `struct hmm_buffer` packages source mapping, mirror buffer, size, stats; `hmm_dmirror_cmd()` wraps the private test-module ioctl ABI and records `cpages`/`faults`; many tests toggle THP, hugetlb, protection, fork, mremap, partial unmap, and failure injection flags.
- Dependencies: `lib/test_hmm_uapi.h` private UAPI, `mm/gup_test.h`, `mm/vm_util.h`, kselftest harness, `/dev/hmm_dmirror*` test devices, optional THP/hugetlb support, debugfs `gup_test`.
- Integration role: this is effectively the user-space ABI conformance suite for the HMM test driver, checking both migration correctness and page-table/snapshot semantics seen by devices.
- Risks: tightly coupled to the test kernel module and specialized configs; many tests depend on timing, page size alignment, THP availability, or signal/process behavior; benchmark path mixes correctness and performance reporting.
- Study notes: the most important helpers are `hmm_migrate_sys_to_dev()`, `hmm_migrate_dev_to_sys()`, snapshot tests, and `hmm_gup_test`, which connects HMM residency with GUP/pinning behavior.
