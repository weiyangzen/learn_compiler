# Research: sources/bpftool/src/json_writer.h

Source group: `group-004685-4db316d046a3`
Grouped report: `Docs/researches/groups/group-004685-4db316d046a3_research.md`

## `sources/bpftool/src/json_writer.h`
- Purpose: public interface for the streaming JSON writer used across bpftool.
- Important symbols/config: defines opaque `json_writer_t`, typed emitters for scalars and field pairs, and collection helpers for objects/arrays; uses `__printf` annotations from `<linux/compiler.h>` for format checking.
- Dependencies/integration: included from `main.h`, so it becomes part of the common interface seen by most command modules.
- Risks/study notes: API surface is slightly ahead of implementation in this subset (`jsonw_float`, `jsonw_float_field` are declared but not built in `json_writer.c`); there is no explicit error-reporting channel for I/O failures.
