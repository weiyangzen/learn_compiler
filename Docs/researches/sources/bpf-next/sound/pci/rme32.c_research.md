# Research: sources/bpf-next/sound/pci/rme32.c

Source group: `group-004256-764a93434982`
Grouped report: `Docs/researches/groups/group-004256-764a93434982_research.md`

## `sources/bpf-next/sound/pci/rme32.c`
Purpose: ALSA PCI driver for RME Digi32, Digi32/8, and Digi32 PRO digital interfaces, with explicit half-duplex hardware mode and optional software-assisted full-duplex emulation.

Important symbols/configuration:
- Module params: `index`, `id`, `enable`, and `fullduplex`.
- Device state: `struct rme32` caches write/read control registers (`wcreg`, `rcreg`), S/PDIF flags, stream pointers, frame-size logs, period sizes, and `snd_pcm_indirect` state for emulated duplex.
- Register model is simple MMIO with one shared data buffer: `RME32_IO_DATA_BUFFER`, `RME32_IO_CONTROL_REGISTER`, `RME32_IO_GET_POS`, `RME32_IO_CONFIRM_ACTION_IRQ`.
- Separate PCM capability tables for S/PDIF vs ADAT and half-duplex vs full-duplex (`snd_rme32_*_info`, `*_fd_info`).

Dependencies and integration role:
- Depends on ALSA PCM/control/proc plus `snd_pcm_indirect` for duplex emulation.
- Probe path `snd_rme32_create()` enables PCI, maps BAR0, requests IRQ, builds one S/PDIF PCM and optionally one ADAT PCM, then installs mixer/control and proc interfaces.
- Playback/capture `open()` functions choose S/PDIF vs ADAT mode by toggling `RME32_WCR_ADAT`, expose rate constraints based on current clocking, and mark the shared substream slots.
- Full-duplex mode uses software copies between ALSA buffers and the single hardware ring via `snd_pcm_indirect_*`; half-duplex mmaps the device buffer directly.

Risks:
- The hardware limitation described in the header is real in this code: full duplex is an emulation layer over a single DMA area, so timing and efficiency depend on `snd_pcm_indirect` bookkeeping.
- Playback and capture must agree on period byte size in duplex; both `*_hw_params()` reject mismatches with `-EBUSY`.
- `snd_rme32_put_clockmode_control()` uses `item[0] % 3` even though the info callback exposes 4 modes; that makes `RME32_CLOCKMODE_MASTER_48` unreachable through the control path.
- IRQ handler unconditionally calls `snd_pcm_period_elapsed()` on whichever substreams are present once the shared IRQ bit is set; correctness relies on the hardware generating strictly period-aligned interrupts.

Study notes:
- The key architectural difference from `rme96.c` is the single shared DMA buffer and `fullduplex` workaround.
- For behavior, focus on `snd_rme32_playback_hw_params()`, `snd_rme32_capture_hw_params()`, `snd_rme32_pcm_trigger()`, and the `*_fd_ack()` transfer callbacks.
- Control surface is modest: loopback, input connector, sample clock source, and IEC958 status bits.
