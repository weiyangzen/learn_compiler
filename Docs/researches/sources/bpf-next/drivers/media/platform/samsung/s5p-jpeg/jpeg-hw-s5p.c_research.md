# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-s5p.c

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-s5p.c`
- Purpose: original S5P JPEG register backend for reset, power, encode/decode mode, subsampling, restart interval, interrupt enables, raw output mode, addresses, coefficients, start, status, and compressed-size reads.
- Important symbols: `s5p_jpeg_reset`, `s5p_jpeg_input_raw_mode`, `s5p_jpeg_proc_mode`, `s5p_jpeg_subsampling_mode`, `s5p_jpeg_enc_stream_int`, `s5p_jpeg_outform_raw`, `s5p_jpeg_clear_int`.
- Dependencies/integration: used by `s5p_jpeg_device_run()` and `s5p_jpeg_irq()` in `jpeg-core.c`.
- Risks/study notes: reset and completion are polling/status-register based with no timeout in the reset loop. This backend only visibly supports encode input `RGB565` or raw 4:2:2 and decode output 4:2:2/4:2:0.
