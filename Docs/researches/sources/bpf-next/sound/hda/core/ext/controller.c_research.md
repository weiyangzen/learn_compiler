# Research: sources/bpf-next/sound/hda/core/ext/controller.c

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/core/ext/controller.c`
Purpose: extended controller support for processing pipelines and HDA multilink operations.

Important symbols/configuration:
- Processing-pipe helpers: `snd_hdac_ext_bus_ppcap_enable()`, `snd_hdac_ext_bus_ppcap_int_enable()`.
- Multilink discovery and lifecycle: `snd_hdac_ext_bus_get_ml_capabilities()`, `snd_hdac_ext_link_free_all()`.
- Link lookup helpers by ID/address/name.
- Link power/refcount APIs: `snd_hdac_ext_bus_link_get()/put()`, plus per-link/all-link power up/down and stream-id map helpers.

Dependencies:
- Parsed `bus->mlcap`/`bus->ppcap` capability pointers from base controller capability scanning.
- Uses bus mutex for link refcount/power sequencing.

Integration role:
- Manages external HDA links as first-class objects, including powering links on demand and stopping command DMA when no links remain active.

Risks:
- `snd_hdac_ext_bus_get_ml_capabilities()` initializes `ref_count = 1` for discovered links, so callers need to understand that “1” means link initially on rather than unreferenced.
- Name-based lookup depends on exact codec-name format `ehdaudio%dD%d`.
- Power state polling uses fixed microsecond loops and returns `-EIO` on timeout with no deeper recovery.

Study notes:
- Extended link power is coupled to command DMA state: last link down stops CORB/RIRB DMA.
