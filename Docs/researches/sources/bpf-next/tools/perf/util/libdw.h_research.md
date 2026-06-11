# Research: sources/bpf-next/tools/perf/util/libdw.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/libdw.h`
Public interface for libdw-based addr2line support, with detailed comments describing semantics and ownership. Like `libbfd.h`, it is feature-gated by `HAVE_LIBDW_SUPPORT` and falls back to inline no-op stubs. Integration role is to abstract the chosen symbolization backend from callers. Risk is low; the key contract is success=`1`, failure/not-found=`0`.
