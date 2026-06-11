# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_mipi.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_mipi.h`
Single public sizing helper for MIPI frame buffers. `ia_css_mipi_frame_calculate_size()` combines frame dimensions, `atomisp_input_format`, optional SOL/EOL packets, and embedded-data words into a 32-byte-word buffer size. It depends on stream format and input port definitions and likely feeds `ia_css_stream_config.mipi_buffer_config`. Risk is format/bpp mismatch with actual CSI packing.
