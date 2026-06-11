# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_h1_jpeg_enc.c

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_h1_jpeg_enc.c`
H1 JPEG encoder backend.

- Purpose:
  - Builds JPEG header/quant tables in software, programs H1 encoder registers, and finalizes output payload size after encode.
- Important symbols:
  - `hantro_h1_set_src_img_ctrl()`: sets input row length, right/bottom overfill, and source pixel format.
  - `hantro_h1_jpeg_enc_set_buffers()`: points output stream after prebuilt JPEG header and wires 1/2/3-plane inputs.
  - `hantro_h1_jpeg_enc_set_qtable()`: writes luma/chroma quant tables to contiguous hardware register ranges.
  - `hantro_h1_jpeg_enc_run()`: prepares request controls, assembles JPEG header, switches mode, programs registers, starts encode.
  - `hantro_h1_jpeg_enc_done()`: reads produced bit count from `H1_REG_STR_BUF_LIMIT` and sets capture payload.
- Dependencies:
  - JPEG header builder from `hantro_jpeg.c`.
  - H1 register definitions and format metadata from shared headers.
- Integration role:
  - Encoder-side counterpart to the decoder-heavy rest of the driver; likely selected via `HANTRO_JPEG_ENCODER` codec ops.
- Risks:
  - Output stream size is clipped by `plane_size - header_size`; undersized capture buffers silently reduce available encoded payload room.
  - Assumes destination buffer is CPU-mapped (`vb2_plane_vaddr`) so the header can be assembled in-place.
- Study notes:
  - Hardware writes entropy-coded data directly after the software header, so alignment and header size are ABI-relevant.
