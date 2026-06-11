# Research: sources/bcc/src/cc/bcc_proc.c

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/bcc_proc.c`
Process and system introspection utilities. It resolves executables and shared objects (`which`, `which_so`), iterates executable modules from `/proc/<pid>/maps` with special handling for memfd and zip/apk mappings, enumerates kernel symbols from `/proc/kallsyms`, parses `ld.so.cache`, and heuristically guesses a process language from its executable/maps. Dependencies are substantial: `/proc`, `bcc_elf`, `bcc_perf_map`, `bcc_zip`, ELF/shared-library conventions, and architecture-specific address-space rules. Risks include brittle text parsing of procfs/cache formats, heuristic language detection, and path-length/namespace edge cases.
