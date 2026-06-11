# Research: sources/binutils-gdb/gnulib/import/m4/multiarch.m4

Source group: `group-000423-5a624366d322`
Grouped report: `Docs/researches/groups/group-000423-5a624366d322_research.md`

## `sources/binutils-gdb/gnulib/import/m4/multiarch.m4`
Purpose: detect Apple universal/fat builds driven by multiple `-arch` flags. Important symbols: `gl_MULTIARCH`, `APPLE_UNIVERSAL_BUILD`, `gl_cv_c_multiarch`. Dependencies: compile check for `__APPLE_CC__`, parsing `CC`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS`. Integration role: used by type-size/property probes, notably in `stdint.m4`, where compile-time constants may differ across slices and thus cannot be safely computed once. Risks: shell parsing assumes simple flag tokenization; it only understands a fixed set of arch names. Study notes: a configure-time build-mode probe, not a host probe.
