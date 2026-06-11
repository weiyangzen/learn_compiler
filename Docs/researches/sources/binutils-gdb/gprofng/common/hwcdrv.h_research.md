# Research: sources/binutils-gdb/gprofng/common/hwcdrv.h

Source group: `group-000456-1aa00e272930`
Grouped report: `Docs/researches/groups/group-000456-1aa00e272930_research.md`

## `sources/binutils-gdb/gprofng/common/hwcdrv.h`
- Purpose: public/internal interface definition for hardware-counter drivers, with Linux-vs-Solaris signal selection and libcollector remapping hooks.
- Important symbols/config:
  - `HWCFUNCS_SIGNAL` is `SIGIO` on Linux, `SIGEMT` otherwise.
  - Under `LIBCOLLECTOR_SRC`, many libc/syscall/string functions are macro-remapped to collector wrappers; `free(...)` becomes a no-op macro in that mode.
  - `hwcdrv_api_t` defines the full driver vtable: init/info/MT enable/description/bind/start/overflow/read/restart/suspend/resume/free/per-thread init/fini.
  - Linux-internal definitions: `eventsel_t`, `attr_info_t`, `perfctr_attrs_table`, `hdrv_pcbe_api_t`, `EXTENDED_EVNUM_2_EVSEL`.
- Dependencies: includes `hwcfuncs.h`; when built in collector context it also depends on `collector_module.h` and `libcol_util.h`.
- Integration role: shared contract between generic HWC code (`hwcfuncs.c`), Linux perf driver (`hwcdrv.c`), and in-collector builds. The macro remapping keeps driver code usable both standalone and inside libcollector.
- Risks:
  - Macro substitution under `LIBCOLLECTOR_SRC` materially changes memory-management behavior, especially `free(...)`.
  - Comments/docstrings mention Solaris semantics in a Linux-facing header; callers must choose APIs carefully by platform.
  - `GTXT(x)` becomes identity here in collector mode, so i18n/logging behavior depends on build context.
- Study notes: read this as both API surface and portability shim. The vtable comments are valuable for intended lifecycle order and per-thread expectations.
