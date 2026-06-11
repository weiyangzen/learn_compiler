# Research: sources/bpf-next/sound/core/seq/seq_ports.c

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_ports.c`
- Purpose: sequencer client-port registry plus subscription/connect/disconnect logic and port attach/detach helpers for kernel clients.
- Important symbols: `snd_seq_port_use_ptr()`, `snd_seq_port_query_nearest()`, `snd_seq_create_port()`, `snd_seq_delete_port()/delete_all_ports()`, `snd_seq_set_port_info()/get_port_info()`, `snd_seq_port_connect()/disconnect()`, `snd_seq_event_port_attach()/detach()`.
- Dependencies: client manager, system notifications, module refcounting, list/rwsem/rwlock infrastructure, and callback hooks in `snd_seq_port_callback`.
- Integration role: central fanout point for sequencer addressing; owns port metadata, subscriber lists, first/last subscription callbacks, and deletion cleanup across both source and destination sides.
- Risks/study notes: design comment explicitly calls out linked-list lookup as suboptimal for clients with many ports; connection creation/removal is carefully ordered to avoid concurrent half-deletes; subscriber objects are dual-linked and refcounted across both endpoints.
