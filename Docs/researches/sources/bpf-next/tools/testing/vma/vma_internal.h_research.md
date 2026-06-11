# Research: sources/bpf-next/tools/testing/vma/vma_internal.h

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/testing/vma/vma_internal.h`
- Purpose: userspace shim that masks the real kernel `mm/vma_internal.h` and defines enough types/macros to compile VMA tests outside the kernel.
- Important symbols/config: reuses kernel include guard `__MM_VMA_INTERNAL_H`; forces `CONFIG_MMU` and `CONFIG_PER_VMA_LOCK`; defines bitmap-backed `mm_flags_t` and `vma_flags_t`, `vm_flags_t`, `pgoff_t`, `pgprot_t`, and warning/assertion macros.
- Dependencies: pulls in many kernel headers plus local shims `include/stubs.h`, `include/dup.h`, and `include/custom.h`.
- Integration role: this is the ABI bridge for the test environment; it controls what kernel internals are emulated and how.
- Risks: shadowing the kernel header means divergence from upstream type/layout changes can silently invalidate tests. The file explicitly depends on external code defining `NUM_MM_FLAG_BITS` and `NUM_VMA_FLAG_BITS`.
- Study notes: the typedefs here are foundational for interpreting all VMA test files.
