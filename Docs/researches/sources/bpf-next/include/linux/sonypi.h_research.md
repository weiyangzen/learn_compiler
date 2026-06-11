# Research: sources/bpf-next/include/linux/sonypi.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/sonypi.h`
Legacy Sony VAIO `sonypi` glue header, mostly exposing command numbers used only between the `sonypi` driver and V4L camera support. Nearly all constants are camera-control selectors, many marked obsolete (`GET*` variants), suggesting write-oriented compatibility maintenance more than active feature design. Integration role is narrow: board/driver code can issue these numeric commands without depending on internal driver headers. Study note: this is effectively an ABI constants file; there is no type safety or validation here.
