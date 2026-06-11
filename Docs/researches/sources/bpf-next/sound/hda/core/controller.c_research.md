# Research: sources/bpf-next/sound/hda/core/controller.c

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/core/controller.c`
Purpose: low-level controller mechanics for CORB/RIRB command I/O, PIO fallback, capability parsing, link reset, interrupt control, and DMA buffer allocation.

Important symbols/configuration:
- Command path: `snd_hdac_bus_init_cmd_io()`, `snd_hdac_bus_stop_cmd_io()`, `snd_hdac_bus_send_cmd()`, `snd_hdac_bus_get_response()`, `snd_hdac_bus_update_rirb()`.
- Reset/init path: `snd_hdac_bus_reset_link()`, `snd_hdac_bus_init_chip()`, `snd_hdac_bus_stop_chip()`.
- DMA setup: `snd_hdac_bus_alloc_stream_pages()`, `snd_hdac_bus_free_stream_pages()`.
- Capability parser: `snd_hdac_bus_parse_capabilities()`.

Dependencies:
- Register macros from `sound/hda_register.h`, DMA APIs, `hdac_stream` list owned by the bus.

Integration role:
- Provides the controller-agnostic hardware primitives used by all `azx`-based frontends.

Risks:
- Command response waiting is timing-sensitive; polling mode and “damn long delay” flags exist because some hardware misses normal expectations.
- `snd_hdac_bus_parse_capabilities()` logs unknown capability using `cur_cap` rather than decoded ID, so diagnostics are coarse.
- Several paths treat `0xffff` register reads as controller-in-D3 failure indicators.

Study notes:
- Understanding CORB/RIRB setup and `rirb.cmds[addr]` accounting is key to following all higher-level verb I/O.
