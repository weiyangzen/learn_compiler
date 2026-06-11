# Research: sources/bpf-next/sound/core/pcm_native.c

Source group: `group-004209-7f9402d57a49`
Grouped report: `Docs/researches/groups/group-004209-7f9402d57a49_research.md`

## `sources/bpf-next/sound/core/pcm_native.c`
- Purpose: the main ALSA PCM device implementation for open/close, ioctl dispatch, mmap, poll, hw/sw parameter negotiation, linked-stream actions, and file operations.
- Locking/group model: per-substream locking abstracts spinlock vs mutex via `nonatomic`; linked-stream synchronization is built around `snd_pcm_group`, `snd_pcm_link_rwsem`, `snd_pcm_action_*()` dispatch, and action op tables for start/stop/pause/suspend/resume/reset/prepare/drain.
- HW params engine: `snd_pcm_hw_constraints_init()` installs algebraic rules relating access/format/sample bits/frame bits/rate/period/buffer values; `snd_pcm_hw_constraints_complete()` then intersects runtime hardware limits (`hw.info`, formats, channels, rates, bytes, periods). `snd_pcm_hw_refine()` applies masks, intervals, then iterative dependency rules until convergence.
- Parameter commit path: `snd_pcm_hw_params()` refines, chooses defaults with `snd_pcm_hw_params_choose()`, fills inferred fields via `fixup_unreferenced_params()`, optionally allocates managed DMA pages, invokes driver `.hw_params`, derives runtime alignment/boundary fields, zeroes DMA buffers, updates timer resolution, QoS, and state.
- State/ioctl surface: `snd_pcm_common_ioctl()` covers userspace ABI including `HW_REFINE`, `HW_PARAMS`, `SW_PARAMS`, `STATUS{32,64}`, `PREPARE`, `START`, `DRAIN`, `DROP`, `PAUSE`, `XRUN`, `SYNC_PTR`, read/write frame ioctls, rewind/forward, link/unlink, compat old-API handlers, and kernel-only subset via `snd_pcm_kernel_ioctl()`.
- Data movement/user ABI: read/write and vectored variants validate frame alignment and channel counts before delegating to `snd_pcm_lib_{read,write}{,v}`; `snd_pcm_sync_ptr()` is the explicit shared-memory control/status synchronization path, with a 32-bit compat struct and boundary recalculation.
- MMAP integration: supports separate status/control mappings on selected coherent architectures and data-buffer mappings via driver `.mmap`, `.page`, or default DMA helpers; mmap availability is gated by `SNDRV_PCM_INFO_EXPLICIT_SYNC`, `SNDRV_PCM_INFO_SYNC_APPLPTR`, and user protocol version.
- Integration role: this file is the top-level PCM core glue between VFS/user ABI, low-level driver ops (`open`, `close`, `hw_params`, `prepare`, `trigger`, `copy`, `mmap`, etc.), memory helpers from `pcm_memory.c`, timer hooks from `pcm_timer.c`, and pointer/xfer helpers from `pcm_lib.c`.
- Risks/study notes: many flows intentionally split locks (`buffer_mutex`, stream lock, group lock, global rwsem) to avoid deadlocks; linked-stream operations and drain wait loops are especially subtle; `snd_pcm_hw_params_choose()` hardcodes a preference order that can affect negotiated configurations even when multiple valid solutions exist.
