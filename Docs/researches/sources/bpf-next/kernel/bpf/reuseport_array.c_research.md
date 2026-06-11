# Research: sources/bpf-next/kernel/bpf/reuseport_array.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/reuseport_array.c`
- Implements reuseport socket array maps that store `struct sock *` targets used by BPF reuseport selection helpers.
- Key symbols: `struct reuseport_array`, detach helper `bpf_sk_reuseport_detach()`, alloc/free/lookup/delete/update helpers, `bpf_fd_reuseport_array_lookup_elem()`, and `reuseport_array_ops`.
- Risks/study notes: update path validates socket family/type/protocol/reuseport state and uses both `reuseport_lock` and `sk_callback_lock`; `sk_user_data` is used as a backpointer to the map slot with `SK_USER_DATA_BPF|SK_USER_DATA_NOCOPY`; free path is carefully documented to race safely with detach without holding `reuseport_lock`.
