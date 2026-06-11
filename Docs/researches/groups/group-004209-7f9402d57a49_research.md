## `sources/bpf-next/sound/core/pcm_lib.c`
- Purpose: core ALSA PCM library logic for runtime pointer tracking, XRUN handling, silence injection, hw-parameter interval math, generic ioctls, transfer loops, and channel-map control helpers.
- Important runtime/pointer symbols: `snd_pcm_update_hw_ptr0()` is the central hardware pointer state machine; it reads driver `.pointer`, normalizes against `buffer_size`/`boundary`, handles wraparound, optional jiffies-based sanity checks, updates timestamps, triggers playback silence filling, and calls `snd_pcm_update_state()`.
- XRUN/state handling: `__snd_pcm_xrun()` timestamps and stops the stream as `SNDRV_PCM_STATE_XRUN`; `snd_pcm_update_state()` decides drain completion vs stop-threshold XRUN and wakes sleepers on `sleep`/`tsleep`.
- Silence/data path: `snd_pcm_playback_silence()` and helpers `update_silence_vars()`, `fill_silence_frames()`, `fill_silence()` maintain zeroed playback regions for underrun prevention/free-running modes; data movement goes through `__snd_pcm_lib_xfer()` with `interleaved_copy()` / `noninterleaved_copy()` and driver `.copy` fallback to `copy_{from,to}_iter`.
- HW constraint engine pieces: interval arithmetic (`snd_interval_refine`, `*_mul`, `*_div`, `*_ratnum`, `*_list`, `*_ranges`, `*_step`) plus rule registration wrappers like `snd_pcm_hw_rule_add()`, `snd_pcm_hw_constraint_list()`, `*_ratnums()`, `*_msbits()`, `*_pow2()`, `*_noresample()`. This is the low-level constraint vocabulary later orchestrated by `pcm_native.c`.
- Generic ioctl support: `snd_pcm_lib_ioctl()` implements shared `RESET`, `CHANNEL_INFO`, `FIFO_SIZE`, and `SYNC_ID`; helper implementations use runtime format/access/channels metadata and `snd_pcm_set_sync_per_card()`.
- Integration role: exported helpers are consumed across the PCM core and likely by drivers (`snd_pcm_set_ops`, interval helpers, hw constraint helpers, `__snd_pcm_lib_xfer`, channel-map ctl creation).
- Risks/study notes: correctness is boundary/locking sensitive; `pcm_lib_apply_appl_ptr()` enforces rewind restrictions and can rollback on driver `.ack` failure; `__snd_pcm_lib_xfer()` temporarily drops the stream lock around copies and uses `buffer_accessing` plus explicit DMA sync calls to coordinate mmap/DMA safety.

## `sources/bpf-next/sound/core/pcm_local.h`
- Purpose: private header wiring together internal PCM core helpers shared across implementation units.
- Important symbols: extern `snd_pcm_known_rates`; prototypes for interval math, appl_ptr update, hw/state update, XRUN, silence fill, group init, sync-stop, and timer hooks.
- Inline helpers: `snd_pcm_avail()` / `snd_pcm_hw_avail()` dispatch to playback vs capture availability functions; `snd_pcm_dma_buffer_sync()` only performs explicit sync when `SNDRV_PCM_INFO_EXPLICIT_SYNC` is set.
- Configuration hooks: timer APIs are compiled to real functions under `CONFIG_SND_PCM_TIMER`, otherwise empty stubs; `PCM_RUNTIME_CHECK` centralizes runtime null checking.
- Iteration helper: `for_each_pcm_substream` abstracts traversal across playback/capture substream lists.
- Integration role: the header is the narrow internal contract between `pcm_lib.c`, `pcm_native.c`, `pcm_memory.c`, `pcm_timer.c`, and `pcm_misc.c`.
- Risks/study notes: this file exposes which cross-file dependencies are considered internal-only; anything declared here is likely part of the PCM core’s implementation boundary rather than public ALSA API.

## `sources/bpf-next/sound/core/pcm_memory.c`
- Purpose: PCM DMA buffer preallocation, managed-buffer setup, dynamic allocation/free, and procfs-facing prealloc tuning.
- Configuration/module params: `preallocate_dma`, `maximum_substreams`, `max_alloc_per_card`, and hard minimum fallback size `snd_minimum_buffer` control eager allocation policy and card-wide accounting.
- Important allocation flow: `do_alloc_pages()` reserves per-card byte budget under `card->memory_mutex`, picks DMA direction from stream type, calls `snd_dma_alloc_dir_pages()`, and corrects accounting if actual size differs; `do_free_pages()` reverses accounting then frees.
- Preallocation behavior: `preallocate_pcm_pages()` halves requested size on `-ENOMEM` unless `no_fallback`; `preallocate_pages()` stores DMA device metadata, optionally allocates initial pages, sets `buffer_bytes_max`, proc entries, and `managed_buffer_alloc`.
- Managed/dynamic buffer APIs: `snd_pcm_set_managed_buffer(_all)` mark substreams so core allocates before `hw_params`; `snd_pcm_lib_malloc_pages()` chooses preallocated vs fresh DMA buffer and binds it to runtime; `snd_pcm_lib_free_pages()` releases only non-preallocated runtime buffers.
- Procfs integration under `CONFIG_SND_VERBOSE_PROCFS`: `prealloc` and `prealloc_max` entries expose/allow resizing with runtime-open exclusion via `pcm->open_mutex`.
- Integration role: used from `pcm_native.c` during `snd_pcm_hw_params()` / `hw_free()` for managed buffers; depends on substream DMA metadata being initialized earlier.
- Risks/study notes: card-wide memory accounting must stay balanced across partial failures; fixed-size preallocation (`dma_max == 0`) deliberately turns later oversize allocations into hard `-ENOMEM`; procfs resizing swaps DMA buffers only when no runtime exists.

## `sources/bpf-next/sound/core/pcm_misc.c`
- Purpose: PCM format metadata table plus helpers for format properties, silence patterns, and rate-mask/rate-list conversions.
- Important symbols: `pcm_formats[]` is the authoritative local table mapping `snd_pcm_format_t` to logical width, physical width, endian/signedness flags, and up to 8 bytes of canonical silence pattern.
- Format helpers: `snd_pcm_format_signed/unsigned/linear`, `snd_pcm_format_little_endian/big_endian`, `snd_pcm_format_width`, `snd_pcm_format_physical_width`, and `snd_pcm_format_size` all validate against that table.
- Silence helper: `snd_pcm_format_set_silence()` either `memset`s or pattern-copies based on signedness/physical width; this is used indirectly by playback silence fill paths in `pcm_lib.c`.
- Rate helpers: `snd_pcm_hw_limit_rates()` derives `rate_min/rate_max` from `snd_pcm_known_rates`; `snd_pcm_rate_to_rate_bit()` and reverse mapping bridge sample-rate integers and ALSA `SNDRV_PCM_RATE_*` bits.
- Special mask semantics: `snd_pcm_rate_mask_intersect()` treats `SNDRV_PCM_RATE_CONTINUOUS` and `SNDRV_PCM_RATE_KNOT` as dominant/sanitized categories rather than ordinary bit intersections.
- Integration role: utility layer consumed by configuration code (`pcm_native.c`) and transfer/silence logic (`pcm_lib.c`).
- Risks/study notes: formats with undefined `phys` or `signd/le == -1` intentionally reject some property queries; silence generation assumes valid physical widths and has optimized cases only for 2/3/4/8-byte patterns.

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

## `sources/bpf-next/sound/core/pcm_param_trace.h`
- Purpose: tracepoint definitions for PCM hardware-parameter refinement/debugging when `CONFIG_SND_DEBUG` enables `pcm_param_trace.h` inclusion with trace points.
- Important trace events: `hw_mask_param` logs mask-valued parameter changes; `hw_interval_param` logs interval-valued parameter changes. Both include card/device/subdevice, stream direction, parameter type, rule index, total rule count, and before/after state.
- Configuration labeling: `hw_param_labels` enumerates all supported `SNDRV_PCM_HW_PARAM_*` names used by `__print_symbolic`.
- Integration role: used in `pcm_native.c` around constraint refinement and rule application; lets developers inspect which rule or direct constraint changed which hw param.
- ABI/tooling relevance: this is kernel trace instrumentation rather than userspace ABI, but it materially affects observability of constraint solver behavior.
- Risks/study notes: only active in debug builds; trace payload copies 8 `u32` words of mask state, so it assumes the relevant visible portion of `snd_mask` is represented there.

## `sources/bpf-next/sound/core/pcm_timer.c`
- Purpose: slave timer implementation that exposes PCM period timing through the ALSA timer framework.
- Important functions: `snd_pcm_timer_resolution_change()` computes `runtime->timer_resolution` from `rate` and `period_size` using `gcd()` reduction and overflow avoidance; `snd_pcm_timer_init()` creates/registers a per-substream timer object; `snd_pcm_timer_done()` tears it down.
- Timer hardware descriptor: `snd_pcm_timer` uses `SNDRV_TIMER_HW_AUTO | SNDRV_TIMER_HW_SLAVE`, fixed `ticks = 1`, dynamic `c_resolution`, and simple start/stop callbacks that toggle `substream->timer_running`.
- Integration role: invoked by the PCM core through hooks declared in `pcm_local.h`; `pcm_lib.c` calls `snd_timer_interrupt()` on period elapsed when timers are enabled.
- Naming/identity: timer ID encodes card/device/subdevice where subdevice packs substream number and stream direction.
- Risks/study notes: resolution computation can fail if reduced `rate` becomes zero after overflow-avoidance adjustments; timing quality depends entirely on accurate `runtime->rate` and `period_size` already being established by hw params.

## `sources/bpf-next/sound/core/pcm_trace.h`
- Purpose: tracepoint definitions for runtime pointer/XRUN/app pointer debugging under `CONFIG_SND_PCM_XRUN_DEBUG`.
- Important trace events: `hwptr` records pointer reads with IRQ/non-IRQ context and current ring-buffer geometry; `xrun` records XRUN state with current hw pointer/base; `hw_ptr_error` records categorized pointer anomalies; `applptr` records application pointer movement with current avail/period/buffer sizes.
- Integration role: `pcm_lib.c` conditionally defines `CREATE_TRACE_POINTS` and emits these traces from `snd_pcm_update_hw_ptr0()`, `__snd_pcm_xrun()`, `hw_ptr_error(...)`, and `pcm_lib_apply_appl_ptr()`.
- Observability value: these tracepoints are the main structured diagnostics for pointer wrap, lost interrupts, skipped hardware positions, and user appl_ptr updates.
- ABI/tooling relevance: trace-only, but useful for BPF/ftrace/perf consumers inspecting ALSA timing path behavior.
- Risks/study notes: event payloads read live runtime fields; interpretation requires understanding playback vs capture avail semantics and `boundary`/`hw_ptr_base` logic from `pcm_lib.c`.
