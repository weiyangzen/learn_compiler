# Research: sources/bpf-next/tools/testing/shared/linux/cleanup.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/shared/linux/cleanup.h`
Purpose: re-export of kernel `cleanup.h` into the shared userspace include tree. Important symbols: direct include of `../../../../include/linux/cleanup.h`. Dependencies/integration: lets imported kernel code keep using the original header path. Risks/study notes: no local adaptation, so compatibility depends on surrounding shim coverage.
