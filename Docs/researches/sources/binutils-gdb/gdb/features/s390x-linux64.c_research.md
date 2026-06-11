# Research: sources/binutils-gdb/gdb/features/s390x-linux64.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390x-linux64.c`
Generated minimal 64-bit S/390x Linux description. It provides only core64, access, FPR, and `orig_r2`, with no extra Linux metadata or extension features. Integration role is the baseline 64-bit user-space S/390x target description. Risk is mostly compatibility with richer variants: later added pseudo-registers are absent here by design.
