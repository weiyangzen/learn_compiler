# Research: sources/bpf-next/sound/usb/6fire/chip.h

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/6fire/chip.h`
- Purpose: shared top-level runtime definition for the 6Fire driver.
- Important symbols: `struct sfire_chip` holds `usb_device`, `snd_card`, interface reference count, shutdown flag, and child runtimes `midi`, `pcm`, `control`, `comm`.
- Dependencies/config: includes `common.h` forward declarations.
- Integration role: common state passed across all 6Fire submodules.
- Risks: no locking primitives in the struct; concurrency is managed externally per subsystem.
- Study notes: `shutdown` is the key global stop flag checked by URB handlers.
