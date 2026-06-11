# Research: sources/bpf-next/arch/um/kernel/Makefile

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/Makefile`
- Purpose: build rules for UML kernel core objects and generated sources.
- Important symbols: `KCOV_INSTRUMENT := n`, object lists, generated targets `config.c`, `config.tmp`, `capflags.c`, linker-script CPP flags, and sed/shell recipes.
- Dependencies/integration: pulls in `arch/um/scripts/Makefile.rules`, x86 `mkcapflags.sh`, and `.config`.
- Risks/study notes: config/capflags generation is part of UML’s runtime introspection/feature-reporting path; disabling KCOV for UML-specific code is deliberate to avoid early instrumentation crashes.
