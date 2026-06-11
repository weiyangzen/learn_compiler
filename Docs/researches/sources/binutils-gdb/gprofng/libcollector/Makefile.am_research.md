# Research: sources/binutils-gdb/gprofng/libcollector/Makefile.am

Source group: `group-000459-35d7849238cf`
Grouped report: `Docs/researches/groups/group-000459-35d7849238cf_research.md`

## `sources/binutils-gdb/gprofng/libcollector/Makefile.am`
- Purpose: Automake source for building the `gprofng` collector shared modules in this subtree and installing a small public header surface.
- Important configuration: `CSOURCES` defines the main collector core object list; `pkglib_LTLIBRARIES` builds `libgp-collector.la`, `libgp-collectorAPI.la`, `libgp-heap.la`, `libgp-sync.la`, and `libgp-iotrace.la`.
- Compiler/link setup: `AM_CFLAGS` pulls in `GPROFNG_*` and `NOLTO_CFLAGS`; `AM_CPPFLAGS` adds local, `../common`, `../src`, and `../../include`; `AM_LDFLAGS` forces libtool module mode, no versioning, a linker version script, and explicit `-lrt`/`-ldl`.
- Dependencies/integration: `libgp-collector` also includes `$(jdk_inc)` and `-I../../bfd`, indicating Java profiling hooks and binutils/BFD coupling; `libgp-collectorAPI` links directly against `libc` and `dl`.
- ABI/tooling role: `myinclude_HEADERS` exports `collectorAPI.h`, `libcollector.h`, and `libfcollector.h`, so this file defines what gets installed for consumers.
- Risks/study notes: the custom `install-data-local` removes `.la` and `.a` artifacts for most plugin-style libraries after install, which matters for packaging/debugging; the comment about disguising `-lrt` shows link-order sensitivity is already a known issue.
