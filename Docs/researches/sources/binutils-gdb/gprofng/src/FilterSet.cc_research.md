# Research: sources/binutils-gdb/gprofng/src/FilterSet.cc

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/FilterSet.cc`
- Purpose: constructs and combines the default numeric filters for a `DbeView`/`Experiment`.
- Important configuration: manifest order of filters is sample, thread, LWP, cpu, gcevent; each gets a specific `prop_name` (`SAMPLE_MAP`, `THRID`, `LWPID`, `CPUID`, `GCEVENT_MAP`) used in advanced expressions.
- `get_advanced_filter()` ANDs together non-null per-filter expressions, short-circuits to `0` if any filter is explicitly empty, and returns `NULL` when enabled filters impose no restriction.
- Dependencies: `FilterNumeric`, `StringBuilder`, `Experiment`, i18n.
- Integration role: bridge from UI/stateful filter objects to a single boolean expression string.
- Risks/study notes: `gcevent` is appended but there is no manifest constant for its index in `FilterSet.h`; consumers using hard-coded indices must stay aligned manually.
