# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-core.h

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-core.h`
- Purpose: shared internal definitions for the JPEG driver: device/context/queue structs, format flags, variant descriptors, marker bookkeeping, and common constants.
- Important symbols: `struct s5p_jpeg`, `struct s5p_jpeg_ctx`, `struct s5p_jpeg_fmt`, `struct s5p_jpeg_q_data`, `struct s5p_jpeg_variant`, `SJPEG_FMT_FLAG_*`, `SJPEG_*` version enums, `JPEGCTX_*`.
- Dependencies/integration: included by the core and all hardware backends; ties mem2mem/V4L2 abstractions to per-SoC register helpers.
- Risks/study notes: queue data caches parsed-marker positions (`dht`, `dqt`, `sos`, `sof`), so decode correctness depends on `s5p_jpeg_parse_hdr()` populating them consistently. Variant bitfields (`hw3250_compat`, `htbl_reinit`, `hw_ex4_compat`) are central behavior switches.
