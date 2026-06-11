# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_jpeg.c

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_jpeg.c`
Software JPEG header and quant-table assembly for the hardware encoder path.

- Purpose:
  - Maintains a fixed JPEG/JFIF header template, injects dimensions/Huffman tables, scales quant tables by quality, and emits hardware-reordered quant tables.
- Important symbols/configuration:
  - Fixed offsets like `LUMA_QUANT_OFF`, `HEIGHT_OFF`, `HUFF_*_OFF` encode the internal header layout contract.
  - `hantro_jpeg_header[]`: padded template ending at an 8-byte-aligned SOS payload boundary.
  - `jpeg_scale_qp()`, `jpeg_scale_quant_table()`, `jpeg_set_quality()`: translate quality to scaled file-order and hardware-order quant tables.
  - `hantro_jpeg_header_assemble()`: copies template, patches dimensions/Huffman tables, computes quant tables.
- Dependencies:
  - V4L2 JPEG reference tables and zigzag ordering.
  - `hantro_jpeg_ctx` from `hantro_jpeg.h`.
- Integration role:
  - Pure software pre-processing used by the H1 JPEG encoder backend before hardware writes compressed scan data.
- Risks:
  - Hard-coded byte offsets make this file fragile to any template edit; the `static_assert`s only guard size/alignment, not semantic offsets.
  - Quality scaling is nonlinear and clamped to `[1,255]`; behavior at low/high quality is intentional but worth preserving.
- Study notes:
  - Two quant-table layouts are produced simultaneously: JPEG file order and hardware register order.
