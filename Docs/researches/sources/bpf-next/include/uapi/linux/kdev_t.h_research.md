# Research: sources/bpf-next/include/uapi/linux/kdev_t.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/kdev_t.h`
Purpose: exports legacy device-number packing macros for userspace builds. Important symbols: `MAJOR`, `MINOR`, `MKDEV`, guarded out under `__KERNEL__`. Dependencies/integration: trivial helper header for programs still taking these macros from kernel UAPI rather than libc. Risks/study notes: this is the old 8:8 split form, so modern large dev_t handling may rely on libc/macros elsewhere.
