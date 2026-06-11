# Research: sources/bpf-next/net/netfilter/xt_owner.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_owner.c`
- Purpose: `owner` match for locally generated traffic, based on socket existence and socket file credentials.
- Key symbols: `owner_check()` validates match bits and userns-consistent UID/GID ranges; `owner_mt()` looks up `skb` socket, enforces netns match, then checks `fsuid`, `fsgid`, and optionally supplementary groups.
- Dependencies/integration: only registered on `LOCAL_OUT` and `POST_ROUTING` for IPv4/IPv6; relies on `skb_to_full_sk()`, `sock_net()`, and RCU-safe access to `sock->file->f_cred`.
- Risks/study notes: semantics around missing sockets are inverted carefully: absence can still satisfy rules like `! --socket-exists`. User namespace validation is a key safety gate.
