# Research: sources/bpf-next/tools/testing/vma/include/dup.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/vma/include/dup.h`
Purpose: large duplicated kernel-type/API header for VMA tests, carrying structs, flag enums, helpers, iterators, and compatibility glue needed by imported `mm/vma*.c`. Important symbols/config: `struct mm_struct`, `vm_area_struct`, `vm_operations_struct`, `vm_area_desc`, `mmap_action`, `vma_flags_t` bit definitions/macros, iterator helpers, and many inline helpers like `vm_flags_*`, `vma_test_*`, `vfs_mmap()`, `vma_set_page_prot()`. Dependencies/integration: works with `custom.h` and `stubs.h` to emulate just enough of mm internals and maple-tree iteration; also exposes shadow-stack and pkey-related flag definitions for tests. Risks/study notes: this file is the heart of the userland mm ABI model; it must track kernel structure/flag evolution closely, and many helpers are transitional (“temporary until VMA flags conversion complete”), so drift is the main maintenance risk.
