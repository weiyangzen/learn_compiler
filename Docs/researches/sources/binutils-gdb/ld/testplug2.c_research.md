# Research: sources/binutils-gdb/ld/testplug2.c

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testplug2.c`
Second test plugin focused on non-object IR files plus `get_input_file`, `get_view`, and `release_input_file`. It auto-claims `func.c`/`libfunc.a`, checks file size/view contents, verifies descriptor release, and can dump resolutions through `tv_get_symbols_v2`. Depends on plugin callbacks and `filenames.h` path-separator helpers. Study note: this is the main executable spec for `plugin.c`’s file-view lifetime rules.
