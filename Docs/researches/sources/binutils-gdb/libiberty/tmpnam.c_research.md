# Research: sources/binutils-gdb/libiberty/tmpnam.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/tmpnam.c`
- Purpose: insecure fallback `tmpnam`.
- Important symbols/config: global `tmpnam_buffer` and `tmpnam_counter`; name template is `P_tmpdir "/t<pid>.<counter>"`; loops with `fopen(...,"r")` to probe existence.
- Dependencies/integration/risks/study notes: depends on stdio and `getpid`. This is explicitly legacy compatibility code. Risks are severe and visible: TOCTOU race, predictable names, static shared buffer, and `tmpnam_counter` only increments on collision, so repeated successful calls can return the same path.
