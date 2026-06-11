# Research: sources/bpf-next/sound/pci/mixart/mixart.c

Source group: `group-004252-5e210d130ed3`
Grouped report: `Docs/researches/groups/group-004252-5e210d130ed3_research.md`

## `sources/bpf-next/sound/pci/mixart/mixart.c`
- Purpose: top-level miXart ALSA driver logic: PCI probe/remove, PCM open/close/prepare/trigger/hw_params, pipe/stream lifecycle, procfs helpers, and manager/card allocation.
- Important symbols/configuration: module params `index[]`, `id[]`, `enable[]`; `snd_mixart_ids`; pipe state helpers `mixart_set_pipe_state()` and `mixart_set_clock()`; stream control `mixart_set_stream_state()`; PCM ops tables for analog/digital playback and capture.
- Dependencies: internal headers `mixart.h`, `mixart_core.h`, `mixart_hwdep.h`, `mixart_mixer.h`; ALSA PCM/control/info APIs; PCI/DMA/IRQ APIs; mailbox send helpers from `mixart_core.c`; firmware setup from `mixart_hwdep.c`.
- Integration role: bridges ALSA substreams to embedded-firmware “pipes” and “streams”; owns bufferinfo/flowinfo setup seen by firmware; creates up to `MIXART_MAX_CARDS` ALSA cards under one PCI manager object.
- Resource model: `snd_mixart_add_ref_pipe()` lazily creates streaming groups and binds `flowinfo`/`bufferinfo` entries; open starts the pipe, prepare sets global sample rate/clock, `hw_params` sets stream format and DMA buffer addresses, trigger sends nonblocking stage start/stop messages.
- Proc/debugging: exposes `board_info`, `mixart_BA0`, and `mixart_BA1` proc entries for firmware/system-load inspection and raw BAR reads.
- Risks: shared sample-rate policy is global through `mgr->sample_rate` and `ref_count_rate`; one stream can constrain all others; `snd_mixart_probe()` registers cards before firmware setup and cards are registered again after firmware setup in `mixart_hwdep.c`, so lifecycle expectations are subtle; pipe reference logic mixes playback/capture usage with monitoring usage and needs careful sequencing.
- Study notes: read this together with `mixart_core.c`; ALSA callbacks mostly marshal into mailbox commands rather than touching hardware directly.
