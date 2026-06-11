# Research: sources/bpf-next/drivers/media/platform/st/sti/hva/hva.h

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva.h`
- Purpose: central ABI for the HVA driver family. Defines per-frame/per-stream metadata, per-instance context, per-device state, encoder backend interface, and debugfs hooks.
- Important symbols: `struct hva_ctx` is the runtime center of the driver and carries V4L2 FH, controls, stream/frame formats, current encoder, counters, and locking. `struct hva_dev` owns global V4L2/m2m state, hardware resources, encoder registry, and instance table. `struct hva_enc` defines the codec backend contract (`open`, `close`, `encode`).
- Dependencies: V4L2 core, control framework, vb2/v4l2 buffer types, mem2mem framework, Linux DMA types, and optional debugfs.
- Integration role: shared contract between `hva-v4l2.c`, hardware support, and encoder-specific implementation files. External encoder objects `nv12h264enc`/`nv21h264enc` are declared here.
- Risks: many fields are mutated across ioctl, worker, and interrupt/power-management-adjacent paths; correctness depends on consistent locking by callers. `HVA_MAX_*` limits are compile-time fixed and shape registration/instance behavior.
- Study notes: read `hva_ctx` and `hva_dev` first; they explain most of the data flow in `hva-v4l2.c`. The `flags` bits (`HVA_FLAG_STREAMINFO`, `HVA_FLAG_FRAMEINFO`) gate several format decisions.
