# Research: sources/bpf-next/include/asm-generic/ioctl.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/ioctl.h`
- Purpose: extends generic UAPI ioctl encoding with kernel-side type-size checking.
- Key symbols: `_IOC_TYPECHECK(t)` using an extern invalid symbol to force compile-time failure.
- Dependencies/integration: included by kernel code constructing ioctl numbers.
- Risks/study notes: relies on `sizeof(t) == sizeof(t[1])` trick to reject non-types/non-arrays; ABI bits still come from UAPI header.
