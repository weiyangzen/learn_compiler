# Research: sources/bcc/src/cc/api/BPFTable.cc

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/api/BPFTable.cc`
Implements runtime table wrappers for generic maps, stack traces, perf buffers, perf event arrays, program arrays, cgroup arrays, devmaps, xskmaps, sockmaps, and sockhashes. Core dependencies are `TableDesc`, raw bpf syscalls via `libbpf.h`, CPU enumeration helpers, `perf_reader`, and symbolization helpers (`bcc_symcache_*`, `bcc_buildsymcache_*`). Integration role is translating generic map metadata into typed C++ operations with error-rich `StatusTuple` returns. Risks: several clear/remove paths are explicitly non-atomic, stack-symbol resolution caches require explicit lifetime management, and epoll/perf-buffer open/close order is delicate under partial failure.
