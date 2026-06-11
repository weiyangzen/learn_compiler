# Research: sources/binutils-gdb/gnulib/Makefile.am

Source group: `group-000416-b69360b4b02d`
Grouped report: `Docs/researches/groups/group-000416-b69360b4b02d_research.md`

## `sources/binutils-gdb/gnulib/Makefile.am`
- Purpose: automake source for the gnulib subtree wrapper.
- Important symbols/config: sets `MAKEOVERRIDES =` to prevent the top-level build from overriding `CC` in a way that breaks gnulib’s own standard-selection logic; `SUBDIRS = import`.
- Integration role: isolates gnulib’s build from top-level `EXTRA_HOST_FLAGS` behavior, especially with older GCCs that need `-std=gnu99`/`-std=gnu11` preserved in `CC`.
- Risks/study notes: tiny file but build-critical; removing the `MAKEOVERRIDES` workaround can subtly break older toolchains.
