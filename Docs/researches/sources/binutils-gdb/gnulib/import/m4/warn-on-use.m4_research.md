# Research: sources/binutils-gdb/gnulib/import/m4/warn-on-use.m4

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/m4/warn-on-use.m4`
Implements the poisoning preflight used by many wrapper headers. `gl_WARN_ON_USE_PREPARE` only activates under `gl_POSIXCHECK`; for each symbol it tests whether a raw declaration still exists after `#undef`, defines `HAVE_RAW_DECL_*`, and short-circuits later declaration checks by seeding `ac_cv_have_decl_*`. Study note: this is the backbone for gnulib’s compile-time portability warnings, and it works by detecting declaration visibility rather than function existence.
