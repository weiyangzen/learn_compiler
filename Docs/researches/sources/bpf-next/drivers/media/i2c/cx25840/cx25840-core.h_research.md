# Research: sources/bpf-next/drivers/media/i2c/cx25840/cx25840-core.h

Source group: `group-002133-365bbd7ab1cc`
Grouped report: `Docs/researches/groups/group-002133-365bbd7ab1cc_research.md`

## `sources/bpf-next/drivers/media/i2c/cx25840/cx25840-core.h`
Purpose: private interface and shared state definition for the cx25840 multi-file driver.

Important symbols/configuration: `enum cx25840_model` enumerates supported silicon families; `struct cx25840_state` contains device identity, V4L2 subdev/control state, routing/audio/video standard state, firmware-load synchronization objects, optional media pads, and IR private pointer; inline predicates `is_cx2583x/is_cx2584x/is_cx231xx/is_cx2388x/...` centralize model tests.

Dependencies: V4L2 core/controls, I2C, and public `media/drv-intf/cx25840.h` types used indirectly through fields like `enum cx25840_video_input`.

Integration role: shared ABI for the five cx25840 implementation objects. It exposes the internal helpers and companion entrypoints (`cx25840_audio_set_path`, `cx25840_loadfw`, VBI and IR hooks) used across compilation units.

Risks: comments reveal historical naming mismatches (`cx25850-*` in section headers) and the header exports many internals, so module pieces are tightly coupled.

Study notes: this is the quickest way to map persistent device state before diving into the larger `.c` files.
