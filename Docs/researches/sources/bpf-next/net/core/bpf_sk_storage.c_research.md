# Research: sources/bpf-next/net/core/bpf_sk_storage.c

Source group: `group-004046-aa37d48c1d9d`
Grouped report: `Docs/researches/groups/group-004046-aa37d48c1d9d_research.md`

## `sources/bpf-next/net/core/bpf_sk_storage.c`
- Purpose: implementation of socket-local BPF storage maps (`BPF_MAP_TYPE_SK_STORAGE`), including map ops, BPF helper entry points, clone/free hooks for sockets, netlink diagnostic dumping, and BPF iterator support.
- Important symbols/configuration:
  - Lookup/update/delete core:
    - `bpf_sk_storage_lookup()`, `bpf_sk_storage_del()`, `bpf_sk_storage_free()`
    - fd-based map ops: `bpf_fd_sk_storage_lookup_elem()`, `_update_elem()`, `_delete_elem()`
    - `sk_storage_map_ops` wires this file into generic BPF map infrastructure.
  - Lifetime/clone:
    - `bpf_sk_storage_clone_elem()` copies one element, honoring `BPF_SPIN_LOCK` fields with locked copy helpers.
    - `bpf_sk_storage_clone()` copies only elements from maps marked with `BPF_F_CLONE`.
  - Helper ABIs exposed to BPF programs:
    - `bpf_sk_storage_get_proto`, `bpf_sk_storage_delete_proto`
    - tracing-specific variants `bpf_sk_storage_get_tracing_proto`, `...delete_tracing_proto`
  - Resource accounting:
    - `bpf_sk_storage_charge()` and `_uncharge()` account against `sk->sk_omem_alloc` and enforce `sock_net(sk)->core.sysctl_optmem_max`.
  - Diagnostics:
    - `bpf_sk_storage_diag_alloc()`, `_free()`, `_put()` serialize per-socket storage into nested netlink attrs.
  - Iteration:
    - `bpf_sk_storage_map_seq_find_next()` walks map buckets under RCU.
    - `bpf_sk_storage_map_reg_info` registers iterator target `"bpf_sk_storage_map"` via `late_initcall`.
- Dependencies:
  - Generic local-storage framework: `linux/bpf_local_storage.h` helpers like `bpf_local_storage_lookup/update/destroy/alloc`.
  - Socket internals: `struct sock`, refcounts, `sk_bpf_storage`, `sk_omem_alloc`.
  - BTF/BPF verifier metadata: `btf_sock_ids`, `ARG_PTR_TO_BTF_ID_*`, spin-lock-aware map value copy.
  - Netlink diagnostics and seq/bpf iter plumbing.
- Integration role:
  - Bridges socket objects to generic BPF local storage so BPF programs and fd-based syscalls can attach typed per-socket state.
  - Hooks into socket destruction/clone paths through exported/free functions rather than being standalone.
  - Exposes both syscall-facing map operations and in-kernel helper prototypes for verifier/runtime use.
- Risks:
  - Concurrency is RCU- and refcount-heavy; correctness depends on `bpf_rcu_lock_held()`, `refcount_inc_not_zero()`, and careful map ref acquisition during clone.
  - Creation/deletion is intentionally blocked on dying sockets to avoid leaks and destruction races.
  - Tracing helpers reject hardirq/NMI context and forbid tracing `bpf_sk_storage*` functions themselves; misuse here would recurse or violate context rules.
  - Memory accounting is tied to socket optmem limits; large values or many entries can fail with `-ENOMEM`.
  - Iterator bucket walking drops/reacquires RCU between buckets, so position bookkeeping (`bucket_id`, `skip_elems`) is subtle.
- Study notes:
  - Read in layers: map ops -> helper ABIs -> diag path -> iterator path.
  - Watch the distinction between fd-based map access (userspace syscalls) and helper-based access from BPF programs.
  - The spin-lock-aware copy branches are the ABI-sensitive part for map value layout and BTF-described fields.
