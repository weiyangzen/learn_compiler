# Research: sources/bpf-next/tools/lib/bpf/bpf_prog_linfo.c

Source group: `group-004424-da2203cce8d5`
Grouped report: `Docs/researches/groups/group-004424-da2203cce8d5_research.md`

## `sources/bpf-next/tools/lib/bpf/bpf_prog_linfo.c`
- Purpose: utility for copying, indexing, and searching BPF program line-info and JITed line-info records obtained from `bpf_prog_info`.
- Important symbols/configuration: private `struct bpf_prog_linfo` stores copied raw xlated and JITed line-info blobs plus per-function indexing arrays; `bpf_prog_linfo__new()` validates `bpf_prog_info`, copies buffers, and conditionally builds JIT mapping state; `dissect_jited_func()` partitions flat JIT line-info by function using JITed symbol start addresses and lengths; `bpf_prog_linfo__lfind()` finds source line info by instruction offset; `bpf_prog_linfo__lfind_addr_func()` finds line info by JITed address within a specific function.
- Dependencies: `<linux/bpf.h>` for `bpf_prog_info` and `bpf_line_info`; `libbpf_internal.h`/`libbpf.h` for declarations; libc allocation/string functions.
- Integration role: supports post-load introspection/debug tooling that needs to map either interpreter instruction offsets or JITed addresses back to line info, presumably for disassembly/profiling/error reporting flows.
- Risks: correctness depends on strict consistency among `nr_line_info`, `nr_jited_line_info`, `nr_jited_ksyms`, `jited_func_lens`, and record sizes returned by the kernel; `dissect_jited_func()` assumes monotonically increasing JIT addresses and exact function-boundary matches; error handling collapses many failures to `EINVAL`, which can obscure root cause.
- Study notes: the implementation is intentionally defensive. It copies kernel-owned variable-size buffers before indexing them, and only enables JIT-aware lookups when the full auxiliary dataset is present. The search helpers are linear scans, so they favor simplicity over asymptotic performance.
