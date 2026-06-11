# Research: sources/bpf-next/tools/perf/util/libbfd.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/libbfd.h`
Feature-gated public API for the libbfd backend. When `HAVE_LIBBFD_SUPPORT` is enabled it exposes addr2line, disassembly, build-id/debuglink, and BPF-symbolization hooks; otherwise it provides inline stubs with consistent failure returns. Integration role is to keep callers simple and buildable across configurations. Risk is mainly in callers assuming support instead of handling stubbed failure paths.
