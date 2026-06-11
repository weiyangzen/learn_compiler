# Research: sources/bpf-next/tools/testing/selftests/kvm/dirty_log_test.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/dirty_log_test.c`
Purpose: correctness-focused dirty logging test covering bitmap dirty log, get+clear mode, and dirty-ring mode. Important symbols: shared guest state (`iteration`, `nr_writes`, `vcpu_stop`), log mode abstraction in `log_modes[]`, ring helpers (`dirty_ring_collect_one()`, `dirty_ring_collect_dirty_pages()`), guest random write loop, and `vm_dirty_log_verify()`. Dependencies/integration: uses raw KVM dirty-log ioctls through helpers, guest modes, semaphores to stop/resume the vCPU, and optional dirty-ring enablement before vCPU creation. Risks/study notes: verification handles subtle dirty-ring reorder/last-entry cases, including nested-EPT retry scenarios; host stops the vCPU before final verification to avoid cross-iteration ambiguity; s390x has custom little-endian bitmap handling and a dirty-ring exclusion.
