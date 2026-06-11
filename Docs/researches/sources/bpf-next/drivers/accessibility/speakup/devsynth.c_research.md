# Research: sources/bpf-next/drivers/accessibility/speakup/devsynth.c

Source group: `group-001016-6d8136069d74`
Grouped report: `Docs/researches/groups/group-001016-6d8136069d74_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/devsynth.c`
- Exposes Speakup synth I/O to userspace through misc devices `/dev/synth` (byte-oriented Latin-1 path) and `/dev/synthu` (UTF-8 decoded into `u16` stream).
- Important functions are `speakup_file_write()` and `speakup_file_writeu()`, `speakup_file_open()` enforcing single-open via `xchg`, and `speakup_register_devsynth()` / `speakup_unregister_devsynth()`. The UTF-8 path uses `synth_utf8_get()` and queues decoded values via `synth_buffer_add()`.
- Dependencies are miscdevice infrastructure, `copy_from_user`, and Speakup global locking (`speakup_info.spinlock`). Risks include partial-write semantics on incomplete UTF-8, a no-op read path, and all writes funneling through shared global synth state.
