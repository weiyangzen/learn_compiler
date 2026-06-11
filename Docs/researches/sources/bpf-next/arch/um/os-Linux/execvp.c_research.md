# Research: sources/bpf-next/arch/um/os-Linux/execvp.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/execvp.c`
Purpose: minimal `execvp`-style path search using a caller-provided buffer instead of allocating internally. Important symbols: `execvp_noalloc()`, optional `TEST` main. Dependencies: `PATH`, `execv()`, and UML allocator abstraction under non-test builds. Integration role: used by helper-launch code where allocations or libc behavior need tighter control. Risks/study notes: faithfully preserves the “permission denied beats not found” behavior; caller must provide a large enough buffer, typically `PATH_MAX`.
