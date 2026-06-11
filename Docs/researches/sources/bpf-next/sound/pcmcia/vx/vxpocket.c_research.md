# Research: sources/bpf-next/sound/pcmcia/vx/vxpocket.c

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/pcmcia/vx/vxpocket.c`
- Purpose: PCMCIA probe/remove, resource assignment, firmware setup trigger, and module parameter plumbing for VXpocket cards.
- Important symbols/configuration: module params `index[]`, `id[]`, `enable[]`, `ibl[]`; `snd_vxpocket_new()` creates the VX core-backed card and configures PCMCIA resources; `vxpocket_config()` requests I/O, IRQ, enables the device, and switches hardware profile based on `prod_id[1]`.
- Dependencies: PCMCIA core, ALSA card core, generic VX infrastructure (`snd_vx_create`, `snd_vx_setup_firmware`, threaded IRQ handlers), and hardware descriptors from this file plus `vxpocket.h`.
- Integration role: top-level module entry for `snd-vxpocket`; selects VXPocket vs VXP440 hardware struct, sets names, and ties PCMCIA lifecycle to ALSA card lifetime.
- Risks: card-slot tracking uses a global bitmask `card_alloc`; failures must unwind that state correctly. String comparison on `link->prod_id[1]` is the only visible hardware variant selector here.
- Study notes: actual PCM/control creation is delegated to the shared VX layer after `snd_vx_setup_firmware()`. `vxpocket_release()` only frees IRQ and disables the device; card teardown is in `vxpocket_detach()`.
