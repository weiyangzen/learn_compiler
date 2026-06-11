# Research: sources/bpf-next/sound/firewire/oxfw/oxfw.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/oxfw/oxfw.c`
- Purpose: Top-level OXFW FireWire driver: card naming, quirk detection, stream discovery, probe/remove/bus-reset, and model table.
- Important symbols: vendor/model IDs and `compat_info`; `name_card()` reads config ROM strings and firmware ID; `detect_quirks()` applies vendor/model-specific behavior such as speaker controls, Stanton transaction mode, TASCAM extra MIDI ports, or timing/format quirks; `oxfw_probe()` composes discovery, subdevice creation, and hwdep/proc registration.
- Dependencies: All OXFW submodules plus FireWire config-ROM/FCP helpers.
- Integration role: Composition root and quirk router for a heterogeneous family of OXFW970/971-based devices.
- Risks: `oxfw->spec` is reused for different quirk-private structs (`fw_spkr`, `fw_scs1x`), so its meaning is contextual; many behaviors depend on vendor/model strings or config ROM contents rather than stricter protocol probing.
- Study notes: Bus reset handling restarts FCP state, aborts active streams, and re-registers Stanton async addresses when needed.
