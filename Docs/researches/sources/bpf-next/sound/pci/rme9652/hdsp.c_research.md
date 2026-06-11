# Research: sources/bpf-next/sound/pci/rme9652/hdsp.c

Source group: `group-004257-194bae80ccab`
Grouped report: `Docs/researches/groups/group-004257-194bae80ccab_research.md`

## `sources/bpf-next/sound/pci/rme9652/hdsp.c`

- Purpose: ALSA PCI driver for RME Hammerfall DSP-family cards and attached I/O boxes (`Digiface`, `Multiface`, `RPM`, `H9652`, `H9632`). It owns PCI setup, firmware loading, DMA buffer setup, PCM/MIDI/control/hwdep registration, interrupt handling, mixer programming, status reporting, and board-specific clock/sync behavior.

- Important symbols/configuration:
  - Module params: `index[]`, `id[]`, `enable[]` select card instances.
  - Hardware register map is encoded via large `#define`s for control/status/FIFO/MIDI/meter offsets and bitfields (`HDSP_controlRegister`, `HDSP_statusRegister`, `HDSP_*` masks).
  - `struct hdsp` is the main device state: cached control regs, firmware/cache pointers, DMA buffers, PCM/MIDI state, channel counts/maps, mixer matrix, sample rate, PCI/MMIO handles.
  - Channel layout is rate/card dependent via `channel_map_*` tables; `hdsp_set_rate()` switches maps between single/double/quad speed modes.
  - Mixer addressing differs by model/revision via `hdsp_playback_to_output_key()` / `hdsp_input_to_output_key()` and `hdsp_write_gain()`.

- Dependencies:
  - Linux kernel PCI/IRQ/MMIO/firmware/timer/workqueue APIs.
  - ALSA core, PCM, rawmidi, control, hwdep, proc/info APIs.
  - Public ABI depends on `sound/hdsp.h` ioctls and structs such as `hdsp_peak_rms`, `hdsp_config_info`, `hdsp_version`, `hdsp_firmware`.

- Integration role:
  - `snd_hdsp_probe()` allocates `snd_card`, fills `struct hdsp`, then `snd_hdsp_create()` performs PCI enable, BAR remap, IRQ request, DMA allocation, I/O box detection, optional firmware request/upload, hwdep creation, channel init, and ALSA device creation.
  - PCM path: `snd_hdsp_create_pcm()` registers playback/capture ops; runtime constraints are enforced with custom channel/rate rules derived from board mode and AEB presence.
  - MIDI path: two rawmidi ports max, with interrupt-driven input and timer-driven output; input can be deferred to `midi_work`.
  - Control path exposes SPDIF/clock/sync/gain/mixer/loopback/RPM-specific controls through ALSA kcontrols.
  - Hwdep/proc path exposes low-level status, firmware upload, meter reads, and config queries for user space tools.

- Risks and tricky areas:
  - Hardware-specific magic is dense: some registers alias (`HDSP_freqReg == HDSP_resetPointer`), firmware loading depends on FIFO timing, and H9632/H9652 mixer writes require paired 16-bit values packed into dwords.
  - Concurrency is subtle: many paths depend on `hdsp->lock` discipline; some control setters assume exclusivity via matching capture/playback PIDs rather than broader ownership.
  - Rate changes can invalidate DMA/channel assumptions; `hdsp_set_rate()` rejects speed-mode changes while streams are open, but external AutoSync changes remain inherently hard to synchronize.
  - Interrupt handling mixes audio period completion and MIDI servicing; disabling MIDI IRQs until workqueue drain avoids reentry but can hide latency issues.
  - ABI-sensitive paths (`snd_hdsp_hwdep_ioctl()`, meter copy helpers, control enums) must stay consistent with userspace expectations in `sound/hdsp.h`.

- Study notes:
  - Read in layers: probe/init, firmware path, PCM ops, MIDI ops, controls, hwdep ioctls.
  - The card family split is central: external-box cards (`Digiface`/`Multiface`/`RPM`) require I/O-box detection and firmware; `H9652`/`H9632` are more self-contained but have special mixer/meter/gain behavior.
  - `snd_hdsp_set_defaults()` is the best summary of post-init hardware state.
  - `snd_hdsp_initialize_channels()` and the `snd_hdsp_hw_rule_*` functions explain how physical I/O availability is translated into ALSA constraints.
  - For binary/tooling relevance, the most important user-visible interfaces are module params, ALSA controls, hwdep ioctls, and firmware filenames declared with `MODULE_FIRMWARE()`.
