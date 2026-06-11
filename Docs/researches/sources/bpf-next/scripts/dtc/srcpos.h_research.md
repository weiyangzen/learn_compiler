# Research: sources/bpf-next/scripts/dtc/srcpos.h

Source group: `group-004185-cff8d419c085`
Grouped report: `Docs/researches/groups/group-004185-cff8d419c085_research.md`

## `sources/bpf-next/scripts/dtc/srcpos.h`
- Purpose: public interface for source-position tracking used by the lexer/parser and diagnostic code.
- Important symbols/configuration: `struct srcfile_state`, `struct srcpos`, `YYLTYPE` alias, and the `YYLLOC_DEFAULT` macro that wires bison location aggregation into dtc’s source-position model.
- Dependencies: includes `util.h` and stdio/bool types.
- Integration role: shared contract between parser-generated code, `srcpos.c`, and other modules that attach or print source spans.
- Risks and study notes: `srcpos_extend()` links positions into chains, so callers need to respect ownership and free only via `srcpos_free()`; `YYLLOC_DEFAULT` stores `file` from the last RHS symbol on reductions.
