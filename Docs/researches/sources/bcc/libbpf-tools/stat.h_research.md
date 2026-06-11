# Research: sources/bcc/libbpf-tools/stat.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/stat.h`
Local copy of Linux stat mode bits and helper macros (`S_ISREG`, `S_ISDIR`, etc.). It is a portability/support header for tools that need file-type decoding without relying on system headers matching kernel UAPI exactly. No behavior here, just constants and macro ABI.
