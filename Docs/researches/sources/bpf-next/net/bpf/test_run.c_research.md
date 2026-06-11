# Research: sources/bpf-next/net/bpf/test_run.c

Source group: `group-004037-9cd33206c466`
Grouped report: `Docs/researches/groups/group-004037-9cd33206c466_research.md`

## `sources/bpf-next/net/bpf/test_run.c`
- Purpose: central implementation of BPF program test execution across multiple program types: generic, skb, XDP, tracing, raw tracepoint, flow dissector, socket lookup, syscall, nf-hook, and struct-ops-adjacent helpers.
- Core helpers: `bpf_test_timer_*` amortize repeated runs and report average duration while handling reschedule and signal interruption. `bpf_test_finish()` copies result buffers/retval/duration back to userspace with size-clamping semantics.
- XDP path: `xdp_test_run_setup`, `xdp_test_run_batch`, and `bpf_test_run_xdp_live()` simulate live frame processing using a page pool and reusable `xdp_page_head` contexts. It supports XDP pass/drop/redirect/TX emulation and batched execution.
- skb path: `bpf_prog_test_run_skb()` builds a synthetic `sk_buff`, optionally non-linear with frags, maps selected `__sk_buff` fields in/out via `convert___skb_to_skb()` and `convert_skb_to___skb()`, then runs classifier/action/LWT/cgroup-skb programs.
- Context marshaling: `bpf_ctx_init()`/`bpf_ctx_finish()` allocate zero-padded max-sized context blobs and enforce userspace tail-zero validation. Similar validation helpers exist for `__sk_buff`, `bpf_flow_keys`, and `nf_hook_state`.
- Tracing/test hooks: exposes many small `bpf_fentry_test*`, `bpf_modify_return_test*`, and kfuncs purely to exercise attach conventions, return modification, destructor kfuncs, and BTF registration. `bpf_prog_test_run_init()` registers the kfunc/fmodret/dtor sets at late init.
- Raw TP/syscall specifics: raw tracepoint test-run can optionally pin execution to a CPU with `smp_call_function_single()` for non-sleepable programs; syscall test-run uses `bpf_prog_run_pin_on_cpu()`.
- Dependencies: touches many subsystems beyond core BPF: netdevices, page_pool/XDP, sk storage, cgroup storage, tracing/RCU, netfilter, sockets, and BTF/kfunc registration.
- Risks/study notes: this is heavily ABI-sensitive userspace test plumbing. Many paths reject unsupported flag combinations up front, and data/context copy rules are strict. Read by program type, not top-to-bottom; each `bpf_prog_test_run_*` function is effectively a separate harness.
