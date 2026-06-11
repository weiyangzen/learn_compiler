# Research: sources/elfutils/libdw/Makefile.am

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/Makefile.am`
- Purpose: automake recipe for building `libdw` as a static archive, PIC archive, shared object, installed headers, and an internal test program.
- Important configuration: `AM_CPPFLAGS` pulls in `libebl`, `libelf`, `libdwelf`; `libdw_a_SOURCES` enumerates most of libdw; `VERSION = 1`; manifest files aggregate objects from sibling libraries into `libdw.a`.
- Dependencies: links against `../libebl`, `../backends`, `../libcpu`, `../libdwelf`, `../libdwfl`, `../libdwfl_stacktrace`, plus system libs `-ldl -lz -pthread`.
- Integration role: this is the composition point showing that `libdw` is not standalone; its archive and shared object absorb object lists from several elfutils subprojects.
- Risks: manifest-based aggregation is fragile if object lists drift; `--whole-archive` shared linking can expose duplicate/ordering issues; generated `known-dwarf.h` only updates in `MAINTAINER_MODE`.
- Study notes: `dwarf_srclang_check` is the only explicit check here; `libdw.manifest` is generated from object outputs and used as an extra dependency.
