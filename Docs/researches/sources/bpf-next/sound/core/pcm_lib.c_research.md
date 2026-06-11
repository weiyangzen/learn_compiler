# Research: sources/bpf-next/sound/core/pcm_lib.c

Source group: `group-004209-7f9402d57a49`
Grouped report: `Docs/researches/groups/group-004209-7f9402d57a49_research.md`

## `sources/bpf-next/sound/core/pcm_lib.c`
- Purpose: core ALSA PCM library logic for runtime pointer tracking, XRUN handling, silence injection, hw-parameter interval math, generic ioctls, transfer loops, and channel-map control helpers.
- Important runtime/pointer symbols: `snd_pcm_update_hw_ptr0()` is the central hardware pointer state machine; it reads driver `.pointer`, normalizes against `buffer_size`/`boundary`, handles wraparound, optional jiffies-based sanity checks, updates timestamps, triggers playback silence filling, and calls `snd_pcm_update_state()`.
- XRUN/state handling: `__snd_pcm_xrun()` timestamps and stops the stream as `SNDRV_PCM_STATE_XRUN`; `snd_pcm_update_state()` decides drain completion vs stop-threshold XRUN and wakes sleepers on `sleep`/`tsleep`.
- Silence/data path: `snd_pcm_playback_silence()` and helpers `update_silence_vars()`, `fill_silence_frames()`, `fill_silence()` maintain zeroed playback regions for underrun prevention/free-running modes; data movement goes through `__snd_pcm_lib_xfer()` with `interleaved_copy()` / `noninterleaved_copy()` and driver `.copy` fallback to `copy_{from,to}_iter`.
- HW constraint engine pieces: interval arithmetic (`snd_interval_refine`, `*_mul`, `*_div`, `*_ratnum`, `*_list`, `*_ranges`, `*_step`) plus rule registration wrappers like `snd_pcm_hw_rule_add()`, `snd_pcm_hw_constraint_list()`, `*_ratnums()`, `*_msbits()`, `*_pow2()`, `*_noresample()`. This is the low-level constraint vocabulary later orchestrated by `pcm_native.c`.
- Generic ioctl support: `snd_pcm_lib_ioctl()` implements shared `RESET`, `CHANNEL_INFO`, `FIFO_SIZE`, and `SYNC_ID`; helper implementations use runtime format/access/channels metadata and `snd_pcm_set_sync_per_card()`.
- Integration role: exported helpers are consumed across the PCM core and likely by drivers (`snd_pcm_set_ops`, interval helpers, hw constraint helpers, `__snd_pcm_lib_xfer`, channel-map ctl creation).
- Risks/study notes: correctness is boundary/locking sensitive; `pcm_lib_apply_appl_ptr()` enforces rewind restrictions and can rollback on driver `.ack` failure; `__snd_pcm_lib_xfer()` temporarily drops the stream lock around copies and uses `buffer_accessing` plus explicit DMA sync calls to coordinate mmap/DMA safety.
