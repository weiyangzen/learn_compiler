# Research: sources/bpf-next/drivers/media/platform/imagination/e5010-jpeg-enc.c

Source group: `group-002185-a4de3cbe201c`
Grouped report: `Docs/researches/groups/group-002185-a4de3cbe201c_research.md`

## `sources/bpf-next/drivers/media/platform/imagination/e5010-jpeg-enc.c`
- Full V4L2 mem2mem JPEG encoder driver for E5010: format negotiation, crop handling, JPEG header generation, control handling, queue management, IRQ completion, PM, and platform registration.
- Key symbols: `e5010_formats`, `calculate_qp_tables()`, `update_qp_tables()`, `e5010_jpeg_try_fmt()`, `e5010_s_selection()`, `write_header()`, `e5010_irq()`, `e5010_init_device()`, `e5010_device_run()`, `e5010_probe()`.
- Dependencies: V4L2 mem2mem/vb2 DMA-contig/JPEG helper APIs, runtime PM, IRQ, hardware helpers from `e5010-jpeg-enc-hw.*`, and struct definitions in `e5010-jpeg-enc.h`.
- Integration role: exposes one `/dev/video*` M2M node; programs source addresses, crop offsets, strides, subsampling, chroma order, destination buffer, then prepends software-generated JPEG headers to hardware entropy output.
- Visible risks: `calculate_qp_tables()` calls `clamp(val, 1, 255)` without assigning the result, so QP values are not actually clamped; `e5010_irq()` can complete the same buffers twice if both output-address-error and picture-done IRQ bits are set; `e5010_s_selection()` overflow adjustment math appears wrong for width/top correction; header injection in `buf_finish` assumes a CPU-accessible destination mapping.
- Study notes: data flow is unusual: hardware writes compressed payload starting at `dst + HEADER_SIZE`, then `buf_finish` writes the JPEG header into the front of the same capture buffer after completion.
