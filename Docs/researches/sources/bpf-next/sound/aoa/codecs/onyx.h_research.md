# Research: sources/bpf-next/sound/aoa/codecs/onyx.h

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/aoa/codecs/onyx.h`
Register/bitfield definitions for the PCM3052 codec. It defines register numbers, mute/filter/SPDIF bits, and the `FIRSTREGISTER` offset used by the cache logic in `onyx.c`; study note: these constants are effectively the hardware ABI for all register programming in the driver.
