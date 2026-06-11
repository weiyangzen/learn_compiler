# Research: sources/bpf-next/drivers/misc/lkdtm/lkdtm.h

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/lkdtm/lkdtm.h`
- Purpose: shared LKDTM interface header defining crashtype metadata, category declarations, init/exit hooks, and standardized expected-config diagnostics.
- Important symbols/config: `struct crashtype`, `CRASHTYPE()` macro, `struct crashtype_category`, `pr_expected_config()`, and built-in-only `pr_expected_config_param()` which consults boot args via `lkdtm_check_bool_cmdline()`.
- Dependencies: kernel logging and `IS_ENABLED`; external category definitions from peer source files.
- Integration role: contract between `core.c` and all category implementations; also provides the `lkdtm_rodata_do_nothing()` declaration used by permission tests.
- Risks: `pr_expected_config_param()` behaves differently for modules vs built-ins; study callers with that distinction in mind.
- Study notes: category arrays are mutable (`struct crashtype *crashtypes`), not `const`, matching the C files’ static arrays.
