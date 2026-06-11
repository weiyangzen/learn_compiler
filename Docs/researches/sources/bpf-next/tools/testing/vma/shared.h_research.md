# Research: sources/bpf-next/tools/testing/vma/shared.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/vma/shared.h`
Purpose: public helper header for the VMA userspace test suite. Important symbols/config: assertion/test macros (`TEST`, `ASSERT_*`), `vma_iter_prealloc` override controlled by `fail_prealloc`, exported globals like `stack_guard_gap`, and declarations for helper functions in `shared.c` and wrappers in `main.c`. Dependencies/integration: includes generated bit-length config, `maple-shared.h`, `vma_internal.h`, and kernel `mm/vma.h`, making it the main include for local tests. Risks/study notes: the `vma_iter_prealloc` macro is a test fault-injection hook; anything using iterator preallocation in imported code can be forced to hit error paths.
