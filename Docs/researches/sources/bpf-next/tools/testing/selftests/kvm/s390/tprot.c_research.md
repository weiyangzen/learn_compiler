# Research: sources/bpf-next/tools/testing/selftests/kvm/s390/tprot.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/s390/tprot.c`
- Purpose: tests KVM emulation of the s390 `TEST PROTECTION` instruction under storage-key, fetch-protection, and override-bit scenarios.
- Key pieces: `tests[]` is the central scenario table; the guest sets storage keys, then runs stage-batched `tprot` checks via `perform_next_stage()`; the host uses `mprotect()` to force KVM emulation paths and updates CR0 fetch/storage-protection override bits through sync-regs.
- Dependencies / risks / notes: depends on page-0 mapping succeeding for some override scenarios, otherwise those cases are skipped; this is a coordinated host/guest test where page-table sharing is essential to trigger emulation; the best study path is to read `tests[]` as a declarative spec of expected permission outcomes.
