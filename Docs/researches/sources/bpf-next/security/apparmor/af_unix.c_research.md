# Research: sources/bpf-next/security/apparmor/af_unix.c

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/security/apparmor/af_unix.c`
- Purpose: implements AppArmor fine-grained mediation for Unix-domain sockets, covering create/bind/listen/accept/socket options, peer communication, filesystem-backed sockets, and cached label propagation.
- Important symbols: match pipeline (`match_addr`, `match_to_local`, `match_to_sk`, `match_to_cmd`, `match_to_peer`, `match_label`); per-profile permission evaluators (`profile_*_perm`); public hooks like `aa_unix_create_perm`, `aa_unix_bind_perm`, `aa_unix_sock_perm`, `aa_unix_peer_perm`, `aa_unix_file_perm`; cache updaters `update_sk_ctx` / `update_peer_ctx`.
- Dependencies/integration: tightly coupled to AppArmor internal policy/DFA infrastructure (`aa_ruleset`, `aa_policydb`, `aa_do_perms`, audit structs, label APIs) and kernel Unix socket internals (`unix_sock`, `unix_peer`, socket paths, locking, RCU). Filesystem-backed sockets are delegated into file/path mediation via `unix_fs_perm()`.
- Risks/study notes: concurrency and cache coherence are central here: code mixes RCU, socket locks, reference counting, and per-socket cached labels. The distinction between FS sockets, abstract/anonymous addresses, and peer-label mediation is subtle; this file is a good entry point for understanding AppArmor’s newer AF_UNIX policy model.
