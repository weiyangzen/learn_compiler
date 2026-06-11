# Research: sources/bpf-next/net/ethtool/privflags.c

Source group: `group-004059-949fef87abe9`
Grouped report: `Docs/researches/groups/group-004059-949fef87abe9_research.md`

## `sources/bpf-next/net/ethtool/privflags.c`
- Purpose: generic-netlink GET/SET handler for driver private flags, with named bitset encoding.
- Important symbols: `ethnl_get_priv_flags_info()` queries flag count and names from `get_sset_count()`/`get_strings()`, then clamps usable count to 32 because `get_priv_flags()` returns `u32`. `privflags_prepare_data()`, `privflags_reply_size()`, and `privflags_fill_reply()` implement GET. `ethnl_set_privflags()` parses compact or named bitsets and calls `set_priv_flags()`.
- Dependencies: `bitset.h`, `get_priv_flags` / `set_priv_flags`, and string-set support from drivers.
- Integration role: netlink-native replacement for private-flag introspection and mutation, with `ETHTOOL_MSG_PRIVFLAGS_NTF` notifications.
- Risks: the explicit 32-bit clamp means a driver may expose more names than can be mutated/read via `get_priv_flags()`, and the file warns once about that mismatch. Non-compact updates may require allocating the names array for attribute-name resolution.
- Study notes: this is a good file to study named bitset handling in ethnl, especially how kernel-side helpers bridge between raw `u32` storage and netlink bitset encodings.
