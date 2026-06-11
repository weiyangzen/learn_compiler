# Research: sources/bpf-next/scripts/kconfig/preprocess.h

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/preprocess.h`
Purpose: public interface for the Kconfig preprocessor. Key declarations: `enum variable_flavor`, `env_write_dep()`, `variable_add()`, `variable_all_del()`, `expand_dollar()`, `expand_one_token()`. Dependencies: callers must know `struct gstr`. Integration role: minimal boundary between parser code and preprocessing implementation. Risks/study notes: interface is intentionally small; most semantics live in `preprocess.c`.
