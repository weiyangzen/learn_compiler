# Research: sources/bpf-next/drivers/hwtracing/intel_th/msu.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/msu.c`
- Memory Storage Unit output driver. Manages trace buffers, single vs multiblock modes, optional external buffer backends, userspace read/mmap access, window lockout state machine, and IRQ-driven window rotation.
- Important symbols: `struct msc`, `struct msc_window`, `struct msc_iter`; buffer registry `intel_th_msu_buffer_register/unregister`; trace lifecycle `msc_configure()/msc_disable()`; exported `intel_th_msc_window_unlock()`.
- Dependencies/integration: binds to `msc` output subdevices from core/GTH; uses `msu.h` block-descriptor format, `intel_th_trace_*()` controller calls, and optional buffer plugins like `msu-sink.c`.
- Risks/study notes: concurrency is the hard part here: `user_count`, `mmap_count`, `buf_mutex`, per-window `lo_lock`, and IRQ/workqueue interactions jointly protect buffer ownership; multiblock mode depends on precise `WIN_READY/INUSE/LOCKED` transitions and can stop tracing if the next window is unavailable.
