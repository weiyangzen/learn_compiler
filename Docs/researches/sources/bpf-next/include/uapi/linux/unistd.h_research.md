# Research: sources/bpf-next/include/uapi/linux/unistd.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/unistd.h`
Thin wrapper exposing architecture-specific syscall numbers through `<asm/unistd.h>`. Its role is purely to surface the syscall-number ABI under a common include name. There are no symbols beyond the include guard and include directive. Risk/study note: all substantive content is architecture-dependent and not visible here.
