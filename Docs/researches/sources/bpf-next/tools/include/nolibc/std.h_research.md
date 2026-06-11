# Research: sources/bpf-next/tools/include/nolibc/std.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/std.h`
Purpose: early common type definitions for nolibc.

Important symbols/configuration: typedefs for `dev_t`, `ino_t`, `mode_t`, `pid_t`, `off_t`, `time_t`, etc.

Dependencies/integration: includes local `stdint.h`, `stddef.h`, and `<linux/types.h>`; meant to be safe very early in the include graph.

Risks/study notes: this is where nolibc chooses concrete libc-ish types; portability depends on those choices matching the target kernel ABI.
