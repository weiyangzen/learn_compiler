# Research: sources/bpf-next/drivers/media/platform/imagination/e5010-jpeg-enc-hw.c

Source group: `group-002185-a4de3cbe201c`
Grouped report: `Docs/researches/groups/group-002185-a4de3cbe201c_research.md`

## `sources/bpf-next/drivers/media/platform/imagination/e5010-jpeg-enc-hw.c`
- Thin MMIO helper layer for E5010: field writes, busy polling, reset, IRQ status/clear helpers, address/size/stride programming, quantization table writes, and encode start.
- Key symbols: `write_reg_field()`, `write_reg_field_not_busy()`, `e5010_reset()`, `e5010_hw_enable_*()`, `e5010_hw_set_*()`, `e5010_hw_get_output_size()`, `e5010_hw_encode_start()`.
- Dependencies: `readl/writel`, `readl_poll_timeout_atomic`, Jasper/MMU register headers.
- Integration role: centralizes raw register accesses so the higher-level driver can stay mostly V4L2-centric.
- Visible risks: `e5010_hw_enable_manual_clock_gating()` ignores its `enable` argument and always writes `0`; all `*_not_busy` helpers fail if the core never goes idle, so callers must handle partial programming/reset correctly.
- Study notes: `write_reg_field_not_busy()` serializes many register updates on `JASPER_STATUS_CR_JASPER_BUSY_MASK`, which is the main hardware safety check in the shown code.
