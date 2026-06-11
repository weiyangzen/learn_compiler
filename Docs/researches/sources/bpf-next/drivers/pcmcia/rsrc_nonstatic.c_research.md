# Research: sources/bpf-next/drivers/pcmcia/rsrc_nonstatic.c

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/rsrc_nonstatic.c`
This is the dynamic resource manager for `!SS_CAP_STATIC_MAP` sockets, maintaining linked-list databases of free/validated I/O and memory ranges, probing them, allocating windows, and exposing sysfs mutation knobs. Important pieces are `struct socket_data`, interval add/subtract logic, memory validation (`readable`, `checksum`, `do_mem_probe`, `validate_mem`), allocation callbacks (`nonstatic_find_io`, `nonstatic_find_mem_region`), auto-add from parent PCI bridge windows, and sysfs attributes `available_resources_io` / `_mem`. It depends on `cs_internal.h`, `pcmcia_socket` locking/state, PCI bridge resources, and optional `CONFIG_PCMCIA_PROBE` heuristics. Risks/study notes: this code is heuristic-heavy and platform-sensitive, mutates resource databases at runtime, and partial/legacy assumptions around x86 root-bus safety and fake CIS handling are central to understanding failures.
