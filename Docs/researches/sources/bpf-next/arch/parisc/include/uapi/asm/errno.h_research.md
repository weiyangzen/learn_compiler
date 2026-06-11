# Research: sources/bpf-next/arch/parisc/include/uapi/asm/errno.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/errno.h`
Purpose: PA-RISC errno number assignments.

Important symbols/configuration:
- Includes generic base errnos, then defines PA-RISC/HP-UX-compatible values.
- Includes aliases like `EDEADLOCK`, `ECANCELED`, `EREFUSED`.

Dependencies/integration:
- User ABI and kernel/userspace error-number agreement.

Risks/study notes:
- Numbers intentionally diverge from some other Linux arches due to HP-UX heritage.
- Comment explicitly distinguishes Linux-only vs HP-UX-derived ranges.
