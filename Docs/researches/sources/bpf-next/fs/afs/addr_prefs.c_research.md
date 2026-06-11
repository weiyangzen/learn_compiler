# Research: sources/bpf-next/fs/afs/addr_prefs.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/afs/addr_prefs.c`
Purpose: manages per-net address preference rules, including procfs write parsing, rule insertion/deletion, and applying priorities to address lists. Key symbols: `afs_split_string()`, `afs_parse_address()`, `afs_cmp_address_pref()`, `afs_add/del_address_pref()`, `afs_proc_addr_prefs_write()`, `afs_get_address_preferences[_rcu]()`.
Dependencies: procfs/seq_file context, RCU-published `net->address_prefs`, RxRPC peer remote-address lookup, and AFS net-private preference structs from unseen headers. Integration role: policy layer for preferring certain subnets/protocol endpoints.
Risks: preference ordering is hand-maintained and mixes exact/subnet comparisons; parser only accepts `udp`. Study notes: updates are copy-on-write under inode lock and versioned so readers can avoid unnecessary RCU work.
