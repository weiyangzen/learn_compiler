# Research: sources/bpf-next/tools/perf/util/perf_regs.h

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf_regs.h`
- Purpose: public register/SDT dispatch API and backend declarations.
- Important symbols: `SDT_ARG_VALID`, `SDT_ARG_SKIP`, dispatch APIs, per-arch backend prototypes, and `DWARF_MINIMAL_REGS`.
- Dependencies/integration: shared by register CLI parsing, sample decoding, SDT probe handling, and arch backends.
- Risks/study notes: header is effectively an ABI contract between generic code and arch-specific implementations; missing backend support degrades at runtime, not compile time.
