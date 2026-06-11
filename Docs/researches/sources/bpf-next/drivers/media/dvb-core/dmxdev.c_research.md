# Research: sources/bpf-next/drivers/media/dvb-core/dmxdev.c

Source group: `group-002104-24c866696b73`
Grouped report: `Docs/researches/groups/group-002104-24c866696b73_research.md`

## `sources/bpf-next/drivers/media/dvb-core/dmxdev.c`
Purpose: DVB demux/DVR character-device implementation, with classic ringbuffer I/O plus optional VB2/mmap buffering under `CONFIG_DVB_MMAP`.

Important symbols/configuration:
- Ringbuffer path: `dvb_dmxdev_buffer_write`, `dvb_dmxdev_buffer_read`, `dvb_dvr_read/write`, buffer resize helpers.
- Filter/feed lifecycle: `dvb_dmxdev_filter_set`, `dvb_dmxdev_pes_filter_set`, `dvb_dmxdev_filter_start/stop/reset`, `dvb_dmxdev_add_pid/remove_pid`, section/TS callbacks.
- Optional VB2 path: ioctl cases `DMX_REQBUFS/QUERYBUF/EXPBUF/QBUF/DQBUF`, `dvb_demux_mmap`, `dvb_dvr_mmap`, and `dvb_vb2_*` streaming checks/fill helpers.
- Device lifetime: `dvb_dmxdev_init`, `dvb_dmxdev_release`, open/release handlers, `users/readers/may_do_mmap/exit` coordination.

Dependencies/integration:
- Depends on DVB demux frontend/feed APIs, `dvb_ringbuffer`, timers, waitqueues, and the external `dvb_vb2` helper layer.
- This is the consumer of the DVB mmap config path introduced in `Kconfig`/`Makefile`.

Risks:
- The code maintains two buffering models in parallel; callbacks must choose ringbuffer vs VB2 based on `dvb_vb2_is_streaming()`.
- The comment in `dvb_demux_open()` documents a real lock-model mismatch: VB2 can release only one mutex while this code logically uses two.
- Open-mode handling (`O_RDONLY`, `O_WRONLY`, `O_RDWR`) changes whether ringbuffer allocation and mmap are allowed.
- Error/overflow propagation is buffer-local and wakeup-driven; callers must handle `buffer.error` and timeout states carefully.

Study notes:
- Read it in two passes: first classic demux/filter state machine, then the `#ifdef CONFIG_DVB_MMAP` additions.
- The TS/section callbacks are the key integration points where captured demux data is pushed into either ringbuffer or VB2-backed buffers.
