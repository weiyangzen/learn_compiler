# Research: sources/bpf-next/arch/arm/include/asm/string.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/string.h`
Purpose: declares ARM-optimized string/memory routines and KASAN/FORTIFY interactions. Key symbols/config: `strchr/strrchr`, `memcpy/memmove/memchr/memset`, `memset32`, `memset64`, and KASAN non-instrumented alias redirection to `__mem*`. Dependencies/integration: architecture overrides for libc-like routines, especially for non-instrumented objects. Risks/study notes: the KASAN section is important because it intentionally disables fortify builtins and rewires calls to raw implementations.
