# Research: sources/bpf-next/drivers/pcmcia/pcmcia_cis.c

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/pcmcia_cis.c`
Purpose: higher-level CIS helper layer built on `cistpl.c`, aimed at device drivers. Important symbols: `pccard_read_tuple()` reads and parses one tuple; internal `pccard_loop_tuple()` underpins exported `pcmcia_loop_config()`, `pcmcia_loop_tuple()`, and `pcmcia_get_tuple()`; `pcmcia_do_loop_config()` converts CFTABLE entries into `pcmcia_device` resource/vpp settings before calling driver-provided config checks; `pcmcia_get_mac_from_cis()` extracts Ethernet MACs from `CISTPL_FUNCE`. Dependencies: tuple walking/parsing from `cistpl.c`, CIS tuple structs, `struct pcmcia_device` configuration fields, and networking helpers under `CONFIG_NET`. Integration role: main convenience API used by 16-bit PCMCIA client drivers to choose configs and query tuple contents without duplicating parser logic. Risks/study notes: `pcmcia_loop_config()` mutates `p_dev` fields while iterating candidate configurations, so callers should treat them as tentative until their callback succeeds.
