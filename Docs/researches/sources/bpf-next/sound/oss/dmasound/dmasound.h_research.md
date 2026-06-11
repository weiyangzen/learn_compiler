# Research: sources/bpf-next/sound/oss/dmasound/dmasound.h

Source group: `group-004232-b4b54cde4082`
Grouped report: `Docs/researches/groups/group-004232-b4b54cde4082_research.md`

## `sources/bpf-next/sound/oss/dmasound/dmasound.h`
Purpose: shared header for the legacy OSS dmasound subsystem, defining device numbers, global driver state, machine callbacks, translation hooks, queue state, and helper macros.

Important symbols/configuration: OSS minor constants `SND_DEV_*`; `MACHINE`, `SETTINGS`, `TRANS`, and `struct sound_settings` define the subsystem’s pluggable architecture. `struct sound_queue` is the core queue/ring abstraction for playback/capture. Config-dependent buffer limits (`MIN_BUFFERS`, `MAX_BUFSIZE`, etc.) are set here. `IOCTL_IN/OUT` and `ioctl_return()` wrap OSS ioctl argument handling.

Dependencies: Linux types, user access helpers, module struct, and configuration symbols for platform selection.

Integration role: this is the contract between shared dmasound core and each platform implementation. Platform files fill in a `MACHINE` instance and use globals like `dmasound` and `write_sq`.

Risks: extensive global mutable state and callback tables make ordering and locking important. The queue semantics are nontrivial and platform-specific, especially `active` meaning different things on different machines.

Study notes: read this before any platform file; it explains the architectural model and many otherwise opaque globals/macros.
