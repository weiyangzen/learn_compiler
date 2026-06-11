# Research: sources/bpf-next/sound/pci/echoaudio/echoaudio.h

Source group: `group-004243-c7f14ae2ca92`
Grouped report: `Docs/researches/groups/group-004243-c7f14ae2ca92_research.md`

## `sources/bpf-next/sound/pci/echoaudio/echoaudio.h`
- Purpose: central shared header for Echoaudio cards, defining architecture, card constants, capabilities, runtime state, and low-level helper prototypes.
- Important symbols/config: subsystem IDs (`DARLA20`, `ECHO3G`, etc.), clock and digital-mode enums/bitmasks, gain ranges, pipe states, `struct audiopipe`, `struct audioformat`, `struct echoaudio`, plus many inline pipe/bus count helpers.
- Dependencies/integration: included by per-card top files and shared core/DSP fragments; macros set before inclusion control structure semantics and helper behavior.
- Risks/study notes: many semantics are macro-dependent (`PX_*`, `BX_*`, feature flags), so understanding a given compiled driver requires reading the card-specific preamble first; `struct echoaudio` is large and stateful, spanning DSP, ALSA, MIDI, and PM concerns.
