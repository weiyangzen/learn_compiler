# Research: sources/bpf-next/drivers/pcmcia/cs.c

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/cs.c`
Purpose: core socket lifecycle manager for PCMCIA/CardBus sockets, including registration, event-thread handling, power/reset sequencing, suspend/resume, and sysfs/device-class registration. Important symbols: global `pcmcia_socket_list` and `pcmcia_socket_class`; `pcmcia_register_socket()`/`pcmcia_unregister_socket()`; per-socket thread `pccardd()`; state-machine helpers `socket_insert()`, `socket_remove()`, `socket_setup()`, `socket_shutdown()`, `socket_suspend()/resume()`. Dependencies: socket driver callbacks in `struct pccard_operations`, optional CardBus helpers `cb_alloc()`/`cb_free()`, sysfs helpers, kernel threads/freezer, PM class ops. Integration role: central coordinator between hardware socket drivers and the higher-level 16-bit device-services layer registered through `pccard_register_pcmcia()`. Risks/study notes: multiple locks (`skt_mutex`, `ops_mutex`, `thread_lock`) protect different layers; event handling is asynchronous through `pccardd`; power/reset timing is parameterized by module params and can be hardware-sensitive.
