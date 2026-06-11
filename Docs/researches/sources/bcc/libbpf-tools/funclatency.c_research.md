# Research: sources/bcc/libbpf-tools/funclatency.c

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/funclatency.c`
User-space driver for a latency histogram tracer that targets either kernel functions or user-space symbols. `prog_env` holds CLI state such as unit selection, PID/cgroup filters, interval/duration, and whether to prefer `fentry` over `kprobe`; `parse_arg()` also derives `iterations` from `duration/interval`. The main integration points are CO-RE setup via `ensure_core_btf()`, generated skeleton access through `funclatency_bpf__open/load/attach/destroy`, helper-based symbol resolution for uprobes (`resolve_binary_path()`, `get_elf_func_offset()`), and histogram rendering with `print_log2_hist()`. `try_fentry()` selectively disables either fentry/fexit or kprobe/kretprobe programs before load, so attach mode is decided up front. Risks/study notes: userspace-function mode depends on `:` syntax parsing and ELF symbol offsets; `attach_uprobes()` has an early return path after `strdup()` where `binary` is not freed; cgroup filtering is implemented by writing an opened cgroup FD into `cgroup_map`; interval output clears only `obj->bss->hist`, so behavior assumes the BPF side maintains a single shared histogram in BSS.
