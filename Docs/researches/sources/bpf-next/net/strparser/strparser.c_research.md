# Research: sources/bpf-next/net/strparser/strparser.c

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/strparser/strparser.c`
- Purpose: generic streaming message parser over socket receive buffers or externally supplied skbs. It assembles complete messages across skb boundaries, applies callback-driven parsing, and delivers completed messages upward.
- Important symbols/dependencies: `strp_init()`, `strp_process()`, `strp_data_ready()`, `strp_done()`, `strp_unpause()`, `_strp_msg()` in `skb->cb`, and the internal work/timer machinery. It depends on caller-supplied callbacks (`parse_msg`, `rcv_msg`, optional locking and read_sock hooks), a dedicated workqueue `kstrp`, and socket error reporting when bound to a lower `sk`.
- Integration/risk/study notes: the hard parts are skb cloning/unsharing, `frag_list` growth, and partial-header vs partial-message accounting (`accum_len`, `full_len`, `need_bytes`). Timeout and parser-error paths abort the stream and may set `sk_err`, so upper layers must treat this as a transport-affecting component, not just a passive parser.
