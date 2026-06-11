# Research: sources/bpf-next/drivers/media/common/videobuf2/videobuf2-core.c

Source group: `group-002104-24c866696b73`
Grouped report: `Docs/researches/groups/group-002104-24c866696b73_research.md`

## `sources/bpf-next/drivers/media/common/videobuf2/videobuf2-core.c`
Purpose: central `vb2` queue/buffer state machine for MMAP, USERPTR, DMABUF, request API, polling, mmap/export, file-I/O emulation, and the DVB-oriented thread loop.

Important symbols/configuration:
- `call_memop`/`call_qop`/`call_bufop` wrap optional allocator, driver, and format callbacks; `CONFIG_VIDEO_ADV_DEBUG` adds lifetime counters and balance checks.
- Buffer lifecycle is encoded in `enum vb2_buffer_state`; key transitions are driven by `vb2_core_reqbufs`, `vb2_core_qbuf`, `vb2_buffer_done`, `vb2_core_dqbuf`, `vb2_core_streamon/off`.
- `__prepare_mmap`, `__prepare_userptr`, and `__prepare_dmabuf` are the three memory-model preparation paths.
- `__setup_offsets` encodes MMAP cookies from buffer index + plane index; `MAX_BUFFER_INDEX` is limited by `PAGE_SHIFT` and the bit layout.

Dependencies/integration:
- Depends on queue-provided `q->ops`, allocator `q->mem_ops`, optional `q->buf_ops`, DMA-BUF, media request objects, V4L2 media controller, waitqueues, spinlocks, and mutexes.
- This is the implementation layer used by V4L2 helpers in `videobuf2-v4l2.c` and by allocator backends in `videobuf2-*.c`.

Risks:
- Driver correctness is critical: failed `start_streaming`/`stop_streaming` must return all active buffers, or core emits warnings and force-reclaims.
- Locking is subtle: `q->lock`, `q->mmap_lock`, and `q->done_lock` protect different phases; queue wait paths temporarily drop `q->lock`.
- Request mode and direct `QBUF` mode are mutually exclusive once a queue starts using one mode.
- USERPTR/DMABUF reacquisition paths do complex cleanup/re-init and are easy to reason about incorrectly.

Study notes:
- Trace the steady-state path `REQBUFS -> QBUF -> STREAMON -> buf_queue -> vb2_buffer_done -> DQBUF`.
- File-I/O emulation (`__vb2_init_fileio`, `__vb2_perform_fileio`) is effectively a compatibility layer built on top of streaming buffers.
