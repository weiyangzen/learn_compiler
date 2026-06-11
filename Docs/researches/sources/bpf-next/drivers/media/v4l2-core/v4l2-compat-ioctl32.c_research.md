# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-compat-ioctl32.c

Source group: `group-002271-8bf902a67c87`
Grouped report: `Docs/researches/groups/group-002271-8bf902a67c87_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-compat-ioctl32.c`
- Purpose: compat layer for 32-bit userspace on 64-bit kernels. It translates V4L2 ioctl numbers and marshals 32-bit ABI structs into native kernel `v4l2_*` structs, then copies results back.
- Important symbols: `v4l2_compat_translate_cmd()`, `v4l2_compat_get_user()`, `v4l2_compat_put_user()`, `v4l2_compat_get_array_args()`, `v4l2_compat_put_array_args()`, `v4l2_compat_ioctl32()`. Struct shims include `v4l2_window32`, `v4l2_format32`, `v4l2_create_buffers32`, `v4l2_buffer32`, `v4l2_ext_control32`, `v4l2_event32`, `v4l2_edid32`.
- Dependencies: Linux compat helpers (`compat_ptr`, `copy_from_user`, `copy_to_user`, `get_user`, `put_user`), V4L2 core headers, `video_devdata()`, `file_to_v4l2_fh()`, control lookup via `v4l2_ctrl_find()`, and driver ioctl ops for pointer-control detection.
- Integration role: sits on the `.compat_ioctl` path used by `v4l2-dev.c`; it preserves userspace ABI for legacy 32-bit apps and handles special cases like multiplanar buffers, ext controls payload pointers, EDID pointers, and x86/time32-specific layout differences.
- Risks: ABI correctness is fragile. Pointer fields are intentionally nulled or preserved depending on command semantics; mistakes here silently corrupt userspace interactions. `ctrl_is_pointer()` depends on live control metadata or `vidioc_query_ext_ctrl`, so stale or incomplete driver control definitions would break ext-control copying.
- Study notes: follow the dispatch chain `v4l2_compat_ioctl32` -> translated cmd -> per-struct get/put helpers -> array helpers for planes/ext controls. The file documents which ioctls need translation and why.
