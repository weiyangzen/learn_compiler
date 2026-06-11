# Research: sources/bpf-next/tools/lib/bpf/bpf.c

Source group: `group-004424-da2203cce8d5`
Grouped report: `Docs/researches/groups/group-004424-da2203cce8d5_research.md`

## `sources/bpf-next/tools/lib/bpf/bpf.c`
- Purpose: low-level libbpf syscall wrapper layer for creating/loading/managing BPF maps, programs, links, BTF, tokens, batch map ops, object pin/get, query/info, and newer commands like stream reads and struct_ops association. It is the concrete implementation behind the public API declared in `bpf.h`.
- Important symbols/configuration: `sys_bpf()`/`sys_bpf_fd()` and `sys_bpf_ext()`/`sys_bpf_ext_fd()` centralize `__NR_bpf` invocation; `probe_sys_bpf_ext()` and `probe_memcg_account()` detect kernel feature support; `libbpf_set_memlock_rlim()` and `bump_rlimit_memlock()` manage legacy `RLIMIT_MEMLOCK`; `bpf_prog_load()` contains the most compatibility logic, including retry-on-`EAGAIN`, verifier log retry, and `func_info`/`line_info` record resizing through `alloc_zero_tailing_info()`.
- Dependencies: Linux UAPI types/commands from `<linux/bpf.h>` and `<linux/filter.h>`; libbpf option/versioning helpers and feature probes from `libbpf_internal.h`; public structs/options from `bpf.h`; userspace resource/syscall interfaces from libc/sys headers.
- Integration role: this file is the stable syscall ABI bridge between libbpf callers and the kernel. It converts typed option structs into `union bpf_attr`, gates newer fields through `offsetofend(...)` sizing, and normalizes return/error handling via `libbpf_err_errno()`.
- Risks: behavior is highly kernel-version-sensitive; wrong `attr_sz` or option validation would break backward compatibility; many paths depend on feature probes (`FEAT_*`) and on careful mutual-exclusion checks like `attach_prog_fd` vs `attach_btf_obj_fd`, `relative_fd` vs `relative_id`; link-create fallback to `BPF_RAW_TRACEPOINT_OPEN` changes semantics for older kernels; memlock auto-bump is global state (`memlock_bumped`, `memlock_rlim`).
- Study notes: follow recurring patterns: `OPTS_VALID`/`OPTS_GET`/`OPTS_SET`, `offsetofend(union bpf_attr, ...)`, and `*_fd` helpers that pass returned FDs through `ensure_good_fd()`. `bpf_link_create()` is the densest compatibility switch and a good map of newer attach-type-specific ABI layouts.
