# Research: sources/bpf-next/sound/aoa/aoa.h

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/aoa/aoa.h`
Public AOA core header. It defines `struct aoa_codec`, `struct aoa_fabric`, ALSA helper exports, and GPIO-method externs, establishing the plugin model between codecs, the active fabric, and soundbus devices. Integration-wise this is the central interface contract; study note: comments spell out ownership/refcount assumptions and the “single-card / one active fabric” design bias.
