# Research: sources/bpf-next/drivers/media/platform/imagination/e5010-jpeg-enc.h

Source group: `group-002185-a4de3cbe201c`
Grouped report: `Docs/researches/groups/group-002185-a4de3cbe201c_research.md`

## `sources/bpf-next/drivers/media/platform/imagination/e5010-jpeg-enc.h`
- Shared driver header for E5010 context/device/format definitions and JPEG constants.
- Key symbols: `HEADER_SIZE`, dimension limits/defaults, JPEG marker constants, `struct e5010_q_data`, `struct e5010_dev`, `struct e5010_context`, `struct e5010_fmt`, `to_e5010_context()`, chroma-order and subsampling enums.
- Dependencies: V4L2 ctrl/device/fh headers.
- Integration role: defines the per-instance state model used by ioctl, queue, IRQ, and PM code; also hardcodes header/QP-table related constants that shape userspace-visible buffer sizing.
- Visible risks: `HEADER_SIZE` is a fixed constant, so header generation logic and payload accounting depend on it staying consistent with emitted marker data; `JPEG_MAX_BYTES_PER_PIXEL` is used for conservative capture buffer sizing and directly affects memory pressure.
- Study notes: the important fields to track during execution are `out_queue`/`cap_queue`, `quality`, `update_qp`, and `last_context_run` in `e5010_dev`, which gates whether quant tables are reprogrammed.
