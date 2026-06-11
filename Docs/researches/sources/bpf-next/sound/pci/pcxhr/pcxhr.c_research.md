# Research: sources/bpf-next/sound/pci/pcxhr/pcxhr.c

Source group: `group-004255-d0b249dc6758`
Grouped report: `Docs/researches/groups/group-004255-d0b249dc6758_research.md`

## `sources/bpf-next/sound/pci/pcxhr/pcxhr.c`
- Purpose: top-level PCI/ALSA driver entry for Digigram PCXHR-family cards: PCI ID matching, board parameter selection, PCM ops, clock management, stream trigger flow, proc hooks, and probe/remove.
- Important symbols:
  - `pcxhr_ids[]` and `pcxhr_board_params[]`: product matrix mapping PCI IDs to board names, chip counts, firmware set, and DSP firmware number.
  - `pcxhr_pll_freq_register()`, `pcxhr_get_clock_reg()`, `pcxhr_set_clock()`: internal/external clock programming and DSP timer resync logic.
  - PCM callbacks: `pcxhr_open`, `pcxhr_hw_params`, `pcxhr_prepare`, `pcxhr_trigger`, `pcxhr_stream_pointer`.
  - Stream helpers: `pcxhr_set_stream_state`, `pcxhr_set_format`, `pcxhr_update_r_buffer`, `pcxhr_start_linked_stream`.
  - PCI lifecycle: `pcxhr_probe`, `pcxhr_remove`, `pcxhr_create`, `pcxhr_free`.
- Dependencies/integration:
  - Depends on `pcxhr_core.*` for RMH/DSP messaging, pipe control, interrupts.
  - Depends on `pcxhr_hwdep.*` for firmware download and board bring-up.
  - Depends on `pcxhr_mixer.*` and `pcxhr_mix22.*` for mixer and HR22-specific clock/GPIO helpers.
  - Exposes ALSA PCM devices with managed DMA buffers and procfs diagnostics.
- Risks:
  - `snd_card_register()` is called in `pcxhr_probe()` before firmware setup, and cards are registered again in `pcxhr_dsp_load()` after PCM/mixer creation; this double-registration path should be verified.
  - `pcxhr_start_linked_stream()` ignores intermediate errors while continuing later loops, so the final state may be partially started.
  - The driver serializes setup via mutexes, not spinlocks; threaded IRQ design must remain consistent with message paths to avoid lock inversions.
  - External clock selection can make open fail with `-EBUSY` if clock detection returns zero; behavior depends tightly on DSP readiness.
- Study notes:
  - One manager (`pcxhr_mgr`) can front multiple ALSA cards, each representing a PCM slice of the hardware.
  - Playback uses one pipe per chip with four playback streams; capture can be stereo or split mono depending on module parameter and board type.
  - DSP timer granularity is central: pointer updates and linked-start synchronization are built around mailbox timestamp increments.
