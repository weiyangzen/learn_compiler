# Research: sources/bpf-next/sound/aoa/codecs/onyx.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/aoa/codecs/onyx.c`
Driver for the PCM3052 “Onyx” codec used in newer Apple hardware. Important symbols are the `struct onyx` state/cache, register read/write helpers, ALSA control callbacks (volume, mute, capture source, S/PDIF status/control, filter toggles), transfer constraints (`onyx_transfers`), clock-switch/PM hooks, and the I2C probe/remove path that registers an `aoa_codec`. Dependencies include I2C SMBus, AOA codec/fabric/soundbus APIs, and GPIO reset/amp control; integration role is a codec plugin that exposes mixers and PCM capabilities through soundbus attachment. Risks/study notes: register cache covers write-only registers, analog/SPDIF locks intentionally block some controls while streams are active, and connected-endpoint bitmasks materially change exported controls and transfer tables.
