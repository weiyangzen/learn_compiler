# Research: sources/bpf-next/include/uapi/linux/tiocl.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tiocl.h`
Purpose: console line-discipline helper constants for `TIOCL*` controls. Important symbols: selection operation constants, `struct tiocl_selection`, and additional console blanking/message-redirection/query codes. Integration role: tty/console tools can set/get selection, mouse reporting, blanking, and message routing through `ioctl()`. Risks/study: many commands are value-in-type or legacy VT-specific controls; the ABI is numeric and old.
