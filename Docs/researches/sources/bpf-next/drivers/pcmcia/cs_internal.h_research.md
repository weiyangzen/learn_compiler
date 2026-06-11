# Research: sources/bpf-next/drivers/pcmcia/cs_internal.h

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/cs_internal.h`
Purpose: private internal header shared by PCMCIA core modules. Important symbols: `config_t` for per-function resource ownership, `struct cis_cache_entry`, `struct pccard_resource_ops`, socket/config state flags, callback interface `struct pcmcia_callback`, and prototypes linking `cs.c`, `ds.c`, `cistpl.c`, `pcmcia_resource.c`, and `cardbus.c`. Dependencies: kernel `kref`, `struct pcmcia_socket`, `struct pcmcia_device`, sysfs/binattr declarations. Integration role: internal contract tying the split modules together while keeping socket drivers and device drivers on public `pcmcia/*` headers instead. Risks/study notes: this file is the best map of subsystem boundaries; many functions here assume callers already hold `ops_mutex` or related locks.
