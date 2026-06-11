# Research: sources/binutils-gdb/gprofng/common/gp-experiment.h

Source group: `group-000456-1aa00e272930`
Grouped report: `Docs/researches/groups/group-000456-1aa00e272930_research.md`

## `sources/binutils-gdb/gprofng/common/gp-experiment.h`
- Purpose: central constants header for gprofng experiment format, file/layout names, XML/log token strings, and collector-related environment variable names.
- Important symbols/config: `SUNPERF_VERNUM`/`SUNPERF_VERNUM_MINOR`/`SUNPERF_VERNUM_LEAST` gate on-disk format compatibility; `DESCENDANT_EXPT_KEY` plus `IS_DESC_EXPT`/`IS_FNDR_EXPT` distinguish descendant vs founder experiments; many `SP_*` macros define canonical filenames and XML/log record names.
- Dependencies: includes `Emsgnum.h` for collector/log message category symbols; `IS_DESC_EXPT` uses `strstr`, so users must have string declarations in scope elsewhere.
- Integration role: shared vocabulary between collector, analyzer, and experiment readers/writers; any code emitting files like `log.xml`, `map.xml`, `warnings.xml`, or log command names such as `SP_JCMD_SAMPLE` must match these literals.
- Risks: values are ABI/data-format sensitive; changing version numbers, filenames, or `SP_JCMD_*` tokens can break backward compatibility or post-processing. The descendant-experiment test is substring-based and may misclassify unusual paths.
- Study notes: treat this as a schema/constants file for experiment persistence rather than behavior; review together with code that writes experiment directories and parses log/XML records.
