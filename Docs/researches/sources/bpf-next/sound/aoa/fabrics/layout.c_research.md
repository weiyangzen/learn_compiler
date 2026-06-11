# Research: sources/bpf-next/sound/aoa/fabrics/layout.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/aoa/fabrics/layout.c`
Machine/layout glue for AOA. Important content includes the static `layouts[]` table mapping `layout-id`/`device-id` to codec names and connector maps, `layout_dev` runtime state, the `layout_fabric` callbacks, GPIO-driven mixer/autoswitch controls, and the soundbus probe/remove path that initializes GPIO methods, registers the fabric, and requests codec modules. Dependencies span Open Firmware properties, AOA core, soundbus, GPIO backends, and ALSA control APIs; integration role is the subsystem-specific orchestrator that turns machine metadata into working codec/soundbus bindings. Risks/study notes: much behavior is table-driven and hardware-assumption-heavy, only one `layout_device` is supported, and several comments explicitly call out incompleteness or guessed mappings.
