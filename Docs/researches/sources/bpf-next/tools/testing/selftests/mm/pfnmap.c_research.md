# Research: sources/bpf-next/tools/testing/selftests/mm/pfnmap.c

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/pfnmap.c`
Purpose: harness-based tests for `VM_PFNMAP` mappings, defaulting to `/dev/mem`, validating that basic VM operations behave or fail as expected on PFN-mapped VMAs. Important pieces are `pfnmap_init()` preflight, `find_ram_target()` scanning `/proc/iomem` for a readable RAM window, `test_read_access()` using `sigsetjmp`/`SIGSEGV`, and fixture tests for `madvise`, `munmap` split, `mremap`, and `fork`. Dependencies are `kselftest_harness.h`, `vm_util.h` (`check_vmflag_pfnmap`, `force_read_pages`), `/dev/mem`, `/proc/iomem`, and architecture signal semantics. Risks/study notes: this is explicitly a smoke/regression layer around kernel VMA handling rather than a correctness oracle for device memory contents; `find_ram_target()` returns `-ENOENT` without closing the `FILE *`, a minor leak in the miss path.
