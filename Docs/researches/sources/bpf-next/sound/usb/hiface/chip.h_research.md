# Research: sources/bpf-next/sound/usb/hiface/chip.h

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/hiface/chip.h`
- Purpose: private shared chip state for the hiFace driver.
- Important symbols/configuration: `struct hiface_chip` holds `usb_device`, `snd_card`, and `pcm_runtime`.
- Dependencies/integration: included by hiFace probe and PCM implementation.
- Risks/study notes: intentionally tiny; most runtime behavior is delegated to `pcm.c`.
