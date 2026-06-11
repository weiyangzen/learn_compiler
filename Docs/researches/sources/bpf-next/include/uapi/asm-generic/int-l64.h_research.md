# Research: sources/bpf-next/include/uapi/asm-generic/int-l64.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/int-l64.h`
- Purpose: generic fixed-width integer typedefs for ABIs where `long` is 64-bit.
- Important symbols/config: defines `__s8/__u8` through `__s64/__u64` using `long` for 64-bit types.
- Dependencies/integration: included by low-level UAPI type headers on LP64-style architectures.
- Risks/study notes: exact base types matter for layout and printf compatibility in user-kernel shared structs.
