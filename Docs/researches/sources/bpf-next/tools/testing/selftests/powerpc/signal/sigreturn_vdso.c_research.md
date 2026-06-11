# Research: sources/bpf-next/tools/testing/selftests/powerpc/signal/sigreturn_vdso.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/signal/sigreturn_vdso.c`
Purpose: exercises signal delivery with VDSO in three states: normal, moved, and unmapped. It parses `/proc/self/maps` to locate `[vdso]`, remaps it with `mremap`, later unmaps it entirely, marks the stack executable, then checks signal delivery still works. Dependencies: procfs parsing, `mmap`/`mremap`/`munmap`/`mprotect`, assertions, and POSIX signals. Integration role: tests both VDSO and stack-trampoline signal setup paths mentioned in kernel comments. Risks/study notes: direct assumptions about `/proc/self/maps` formatting and the need for an executable stack when VDSO is absent are key to understanding why this works.
