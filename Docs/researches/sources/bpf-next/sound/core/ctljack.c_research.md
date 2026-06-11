# Research: sources/bpf-next/sound/core/ctljack.c

Source group: `group-004207-0fe6e008c964`
Grouped report: `Docs/researches/groups/group-004207-0fe6e008c964_research.md`

## `sources/bpf-next/sound/core/ctljack.c`
- Purpose: helper to create/read/report simple card-level jack-detection kcontrols.
- Important symbols: template `jack_detect_kctl`, constructor `snd_kctl_jack_new()`, reporter `snd_kctl_jack_report()`.
- Integration: builds `SNDRV_CTL_ELEM_IFACE_CARD` read-only boolean controls, auto-generating names with `" Jack"` suffix unless already present.
- Key behavior: `get_available_index()` scans existing controls via `snd_ctl_find_id()` to avoid name/index collisions; report path updates `kctl->private_value` and emits `snd_ctl_notify(...VALUE...)`.
- Risks: state is stored in `private_value`, so this is only suitable for simple boolean jack presence, not richer payloads.
- Study notes: this file is a thin bridge used by the higher-level jack abstraction in `jack.c`.
