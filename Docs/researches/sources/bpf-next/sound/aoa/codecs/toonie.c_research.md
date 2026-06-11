# Research: sources/bpf-next/sound/aoa/codecs/toonie.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/aoa/codecs/toonie.c`
Very small codec plugin for the Toonie DAC. It exposes fixed playback-only transfer capabilities, minimal PM stubs, and module init/exit that register a single global `struct toonie` as an `aoa_codec`; integration role is the simplest AOA codec path. Risks/study notes: assumes exactly one connected output bit (`connected == 1`) and uses a singleton global instead of per-device probing.
