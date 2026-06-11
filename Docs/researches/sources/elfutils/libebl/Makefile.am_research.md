# Research: sources/elfutils/libebl/Makefile.am

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libebl/Makefile.am`
Build script for internal `libebl` static/PIC archives, listing the full backend-dispatch, naming, validation, note-decoding, unwind, and sample-register source set. It includes `libelf`, `libdw`, and `libasm` headers, emits a manifest for object reuse elsewhere, and shows that perf-sample/unwind support (`eblinitreg_sample.c`) is part of core libebl now.
