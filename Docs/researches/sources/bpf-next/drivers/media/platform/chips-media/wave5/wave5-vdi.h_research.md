# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vdi.h

Source group: `group-002184-25787b159447`
Grouped report: `Docs/researches/groups/group-002184-25787b159447_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vdi.h`
- Purpose: minimal public VDI header.
- Important symbols: `struct vpu_buf`, `VPU_PRODUCT_CODE_REGISTER`, and convenience macros `vpu_write_reg`/`vpu_read_reg`.
- Dependencies: `wave5-vpuconfig.h` and generic kernel headers for memory/device basics.
- Integration role: defines the DMA-buffer carrier type shared across Wave5 layers and exposes top-level init/release entry points.
- Risks: this header exposes only a small subset of the VDI functions implemented in `wave5-vdi.c`; consumers depend on additional declarations coming from other headers in the full tree.
- Study notes: `struct vpu_buf` is the key shared ABI here: coherent size, DMA address, and CPU virtual address travel together everywhere else.
