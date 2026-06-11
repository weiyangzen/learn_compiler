# Research: sources/elfutils/debuginfod/debuginfod.h.in

Source group: `group-004707-20718ec96a3a`
Grouped report: `Docs/researches/groups/group-004707-20718ec96a3a_research.md`

## `sources/elfutils/debuginfod/debuginfod.h.in`
- **Purpose:** Public C API declaration template for the libdebuginfod client library.
- **Important symbols/configuration:** Defines environment variable names controlling client behavior, including `DEBUGINFOD_URLS`, cache path, timeout, progress, verbosity, retry limit, max size/time, extra headers file, and IMA cert path. `DEBUGINFOD_SONAME` is substituted at configure time.
- **API surface:** Session lifecycle (`debuginfod_begin`, `debuginfod_end`), artifact fetchers (`debuginfod_find_debuginfo`, `..._executable`, `..._source`, `..._section`, `..._metadata`), progress callback wiring, verbose FD control, user-data storage, current URL/header inspection, and outgoing HTTP header injection.
- **Integration role:** The server implementation in `debuginfod.cxx` consumes this API when federating local misses to upstream debuginfod servers and when propagating incoming headers.
- **Risks/study notes:** Functions return negative POSIX-style error codes and optionally allocate `*path`, so caller ownership is part of the ABI contract. This file is declarations only; behavior, retry policy, and cache semantics are intentionally not visible here.
