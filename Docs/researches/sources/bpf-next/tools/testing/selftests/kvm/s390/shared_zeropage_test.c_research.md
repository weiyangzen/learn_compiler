# Research: sources/bpf-next/tools/testing/selftests/kvm/s390/shared_zeropage_test.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/s390/shared_zeropage_test.c`
- Purpose: checks that executing a storage-key instruction in an s390 KVM process disables use of the host shared zeropage for that process.
- Key pieces: `maps_shared_zeropage()` uses `PAGEMAP_SCAN` with `PAGE_IS_PFNZERO`; the host faults in anonymous pages before and after VM execution; the guest does a single `sske` and exits via `GUEST_DONE`.
- Dependencies / risks / notes: depends on `/proc/self/pagemap`, `PAGEMAP_SCAN`, and the process-wide nature of shared-zeropage behavior; `madvise(..., MADV_NOHUGEPAGE)` is best-effort, and the test requires the kernel to expose PFN-zero scan info; integration-wise, it is testing a host MM subsystem side effect of running s390 guest storage-key instructions.
