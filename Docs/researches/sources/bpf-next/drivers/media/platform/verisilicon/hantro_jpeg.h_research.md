# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_jpeg.h

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_jpeg.h`
Small interface header for JPEG header assembly.

- Purpose:
  - Defines JPEG header/quant sizes and the transient assembly context.
- Important symbols:
  - `JPEG_HEADER_SIZE` = 624.
  - `struct hantro_jpeg_ctx`: width, height, quality, destination buffer pointer, and two hardware-order quant tables.
  - `hantro_jpeg_header_assemble()`.
- Dependencies:
  - Used by encoder backends and validated against `hantro_jpeg.c` static assertions.
- Integration role:
  - Tiny ABI between JPEG software assembly and hardware programming.
- Risks/study notes:
  - `buffer` must point to writable capture memory large enough for the full header before hardware output begins.
