# Research: sources/bpf-next/include/asm-generic/Kbuild

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/Kbuild`
- Purpose: Kbuild manifest listing asm-generic headers that most architectures must provide or inherit.
- Important symbols: `mandatory-y += ...` entries for core low-level headers like `atomic.h`, `barrier.h`, `io.h`, `uaccess.h`, `video.h`, etc.
- Dependencies/integration: used by kernel header export/build logic, not C code. It defines the expected generic surface for non-UML architectures.
- Risks/study notes: changes here affect arch header completeness and can break architecture builds or userspace header exports. It is a build-contract file, not runtime logic.
