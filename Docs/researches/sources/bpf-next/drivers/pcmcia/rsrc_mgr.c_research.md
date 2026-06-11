# Research: sources/bpf-next/drivers/pcmcia/rsrc_mgr.c

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/pcmcia/rsrc_mgr.c`
Implements the static-resource path for sockets with `SS_CAP_STATIC_MAP` and provides `pcmcia_make_resource()`. Key symbols are `static_init`, `static_find_io`, and exported `pccard_static_ops`; these skip dynamic resource databases and instead derive I/O from `socket->io_offset`. It integrates beneath socket drivers like `soc_common`/`xxs1500` that have fixed mappings. Risks/study notes: `pcmcia_make_resource(start, end, ...)` treats the second parameter as a size, not an absolute end, so the function name/signature is slightly misleading.
