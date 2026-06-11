# Research: sources/bpf-next/sound/firewire/oxfw/oxfw-proc.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/oxfw/oxfw-proc.c`
- Purpose: Procfs diagnostics for currently active and available OXFW stream formations.
- Important symbols: `proc_read_formation()` prints all cached input and output formats, marking the one equal to current formation with `*`; `snd_oxfw_proc_init()` creates `/proc/asound/.../firewire/formation`.
- Dependencies: Current-formation query and format parser from `oxfw-stream.c`, ALSA info helpers.
- Integration role: Debug surface for stream discovery/reconfiguration logic.
- Risks: No locking around format arrays or current-formation reads, so output can race device changes.
- Study notes: The proc output makes the discovered AV/C format list directly visible, which is useful when debugging `assumed` vs explicit LIST-based formats.
