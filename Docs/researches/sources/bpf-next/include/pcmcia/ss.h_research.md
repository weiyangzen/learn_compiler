# Research: sources/bpf-next/include/pcmcia/ss.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/pcmcia/ss.h`
Purpose: core socket-services interface for PCMCIA/CardBus controllers. Important symbols: status/capability/socket flag macros (`SS_*`, `MAP_*`), transport structs (`socket_state_t`, `pccard_io_map`, `pccard_mem_map`), `struct pccard_operations`, and heavyweight `struct pcmcia_socket` carrying resource windows, threading, locks, callbacks, device lists, and CardBus/16-bit split state. Dependencies/integration: central abstraction consumed by higher-level `ds.h` and platform socket drivers; exports registration/event APIs `pcmcia_parse_events()`, `pcmcia_register_socket()`, `pcmcia_unregister_socket()`. Risks are concurrency complexity (`skt_mutex`, `ops_mutex`, `thread_lock`, worker thread events), configuration-dependent members, and subtle resource mode differences between `pccard_static_ops` and `pccard_nonstatic_ops`; study note: this is the anchor header for understanding how 16-bit devices, CIS windows, and controller operations join.
