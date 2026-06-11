# Research: sources/bpftrace/src/stdlib/include/asm/powerpc/ioctl.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/powerpc/ioctl.h`
Purpose: PowerPC ioctl header overriding bit widths and direction values before importing generic logic. Important symbols/configuration: `_IOC_SIZEBITS 13`, `_IOC_DIRBITS 3`, `_IOC_NONE 1U`, `_IOC_READ 2U`, `_IOC_WRITE 4U`. Dependencies: `asm-generic/ioctl.h`. Integration: defines PowerPC request-number encoding rules. Risks/study notes: ioctl-number generation is binary-interface territory, so these preprocessor constants are high-impact.
