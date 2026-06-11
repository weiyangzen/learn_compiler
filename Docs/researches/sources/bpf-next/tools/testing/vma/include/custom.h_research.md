# Research: sources/bpf-next/tools/testing/vma/include/custom.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/vma/include/custom.h`
Purpose: customized kernel declarations for userland VMA testing, mainly around anon_vma behavior, mmap minimums, and write-lock observation. Important symbols: test `struct anon_vma` fields `was_cloned/was_unlinked`, helpers `unlink_anon_vmas()`, `vma_start_write()`, `anon_vma_clone()`, `anon_vma_prepare()`, `vma_lock_init()`, and `TASK_SIZE`. Dependencies/integration: complements `dup.h`/`stubs.h` to let imported `mm/vma*.c` compile and expose testable side effects. Risks/study notes: behavior is intentionally fake but semantically instrumented; e.g. `vma_start_write()` only bumps `vm_lock_seq` so tests can detect writes.
