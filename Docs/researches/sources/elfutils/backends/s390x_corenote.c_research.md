# Research: sources/elfutils/backends/s390x_corenote.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/s390x_corenote.c`
Purpose: 64-bit s390 core-note specialization by setting `BITS 64` and including the shared s390 template. Integration role: reuses `s390_corenote.c` for s390x. Risk/study note: all substantive register/note policy remains in the shared file.
