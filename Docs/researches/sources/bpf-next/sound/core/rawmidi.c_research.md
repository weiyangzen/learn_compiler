# Research: sources/bpf-next/sound/core/rawmidi.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/rawmidi.c`
- Purpose: core ALSA RawMIDI midlayer for open/close, buffering, `read`/`write`/`poll`, ioctl handling, device registration, and bridging low-level driver ops (`open`, `close`, `trigger`, `drain`, `ioctl`) to userspace and in-kernel callers.
- Important symbols: global device registry `snd_rawmidi_devices`; runtime alloc/free via `snd_rawmidi_runtime_create/free`; substream assignment/opening via `assign_substream`, `open_substream`, `close_substream`; data-path helpers `snd_rawmidi_receive`, `snd_rawmidi_kernel_read1`, `snd_rawmidi_kernel_write1`, `snd_rawmidi_transmit_*`; device lifecycle `snd_rawmidi_init/new/free`, `snd_rawmidi_dev_register/disconnect`.
- Configuration/ABI: supports OSS emulation via `CONFIG_SND_OSSEMUL`; UMP-aware alignment/framing via `rawmidi_is_ump()` and `CONFIG_SND_UMP`; defines 32-bit and 64-bit status ioctls (`SNDRV_RAWMIDI_IOCTL_STATUS32/64`); proc reporting includes framing/clock mode.
- Dependencies/integration: depends on ALSA card/device/control/proc infrastructure, waitqueues, locks, module refcounting, and optionally control ioctls for UMP endpoint/block queries. Sequencer code calls exported kernel APIs such as `snd_rawmidi_kernel_open/release/read/write`.
- Risks: `snd_rawmidi_input_params()` computes `err` but always returns `0`, which would hide invalid parameter failures from callers. Buffer ref synchronization relies on timeout polling (`snd_rawmidi_buffer_ref_sync`), so stuck users can degrade close paths. Input/output buffer logic mixes spinlock dropping with user copies, so lifetime correctness depends on `buffer_ref`.
- Study notes: output `avail` means free space, input `avail` means readable bytes; `appl_ptr`/`hw_ptr` are circular buffer indices; UMP mode enforces 4-byte alignment (`align = 3`) and timestamp framing writes fixed 32-byte records.
