# Research: sources/bpf-next/include/net/bpf_sk_storage.h

Source group: `group-003831-9555e3c924de`
Grouped report: `Docs/researches/groups/group-003831-9555e3c924de_research.md`

## `sources/bpf-next/include/net/bpf_sk_storage.h`
Purpose: interface for BPF local storage attached to sockets, including lifecycle hooks, helper prototypes exposed to BPF programs, and optional diagnostic export support.

Important symbols/configuration: `bpf_sk_storage_free()`, helper proto exports (`bpf_sk_storage_get_proto`, `*_delete_*`, tracing variants), clone support `bpf_sk_storage_clone()`, and diag helpers `bpf_sk_storage_diag_alloc/free/put()`. All diagnostic/clone functions are gated by `CONFIG_BPF_SYSCALL`, with inline no-op stubs otherwise.

Dependencies: BPF core types (`struct bpf_func_proto`, `linux/bpf_local_storage.h`), socket core (`struct sock`), sock_diag/BTF UAPI headers, netlink attrs, and skb for diagnostic serialization.

Integration role: bridge between socket lifecycle and generic BPF local-storage infrastructure. It also exposes the helper signatures that verifier/runtime code uses for BPF program access.

Risks: storage cloning and free paths are lifetime-sensitive because sockets can be cloned, diagnosed, and destroyed under RCU-heavy networking code. The config-gated stubs return success/NULL, so callers must be prepared for feature absence without assuming behavior happened.

Study notes: this file is mostly API surface. The most informative split is runtime helper exposure vs. syscall/diagnostic support.
