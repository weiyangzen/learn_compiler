# Research: sources/bpf-next/tools/testing/selftests/mm/vm_util.h

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/vm_util.h`
- Purpose: header companion to `vm_util.c`, exposing pagemap bit definitions, lightweight page-size helpers, procmap wrapper types, and declarations used throughout MM selftests.
- Important symbols/config: pagemap bit macros (`PM_*`), kernel page-flag macros (`KPF_*`), `FORCE_READ`, cached `psize()`/`pshift()`, `struct procmap_fd`, inline logging helpers, `sz2ord()`, and the exported utility prototypes.
- Dependencies/integration: included by userfaultfd tests and other MM selftests; ties together `kselftest.h`, `<linux/fs.h>`, and direct VM/proc ABI constants.
- Risks/study notes: several inline helpers are intentionally header-only to match kselftest idioms; consumers depend on the bit definitions matching current kernel pagemap semantics, so this header is ABI-sensitive.
