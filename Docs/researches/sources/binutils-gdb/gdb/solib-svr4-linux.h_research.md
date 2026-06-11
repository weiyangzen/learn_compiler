# Research: sources/binutils-gdb/gdb/solib-svr4-linux.h

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/solib-svr4-linux.h`
- Purpose: declarations for Linux SVR4 solib subclasses and their factory functions.
- Defines `linux_ilp32_svr4_solib_ops` and `linux_lp64_svr4_solib_ops`, each overriding `fetch_link_map_offsets`.
- Exposes `make_linux_ilp32_svr4_solib_ops` and `make_linux_lp64_svr4_solib_ops`.
- Depends on `solib-svr4.h`, so it is a Linux-specific specialization layer on top of generic SVR4 support.
- Study note: the header makes the design explicit: Linux behavior differs from generic SVR4 mainly by target ABI field layout, not by replacing the overall solib algorithm.
