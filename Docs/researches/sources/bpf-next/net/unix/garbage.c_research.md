# Research: sources/bpf-next/net/unix/garbage.c

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/unix/garbage.c`
- Purpose: garbage collector for AF_UNIX SCM_RIGHTS cycles, tracking inflight Unix-socket file descriptors as a directed graph and collecting dead strongly connected components.
- Important symbols/config: graph types `unix_vertex`/`unix_edge`, global `unix_gc_lock`, graph state machine (`UNIX_GRAPH_*`), edge maintenance (`unix_add_edges`, `unix_del_edges`), Tarjan-style SCC walkers (`unix_walk_scc`, `unix_walk_scc_fast`), and deferred work `unix_gc_work`.
- Dependencies: `scm_fp_list`, Unix receive queues, listener/embryo relationships, file refcounts, and all fd-passing hooks in `af_unix.c`.
- Integration role: correctness backstop for cyclic fd passing; it prevents leaked sockets/files when Unix sockets reference each other via queued SCM_RIGHTS.
- Risks: sophisticated algorithm with concurrency compromises. `MSG_PEEK` can invalidate refcount-based deadness checks, handled via `unix_peek_seq`. Listener embryonic sockets are modeled specially. Misordered edge updates would corrupt GC reachability.
- Study notes: focus first on the high-level model: inflight fd transfer builds a graph, SCCs whose only refs are internal are collectible. Then map that model onto `unix_add_edges()` / `unix_destroy_fpl()` call sites.
