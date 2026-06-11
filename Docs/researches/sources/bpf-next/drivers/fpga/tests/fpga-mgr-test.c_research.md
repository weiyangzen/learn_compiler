# Research: sources/bpf-next/drivers/fpga/tests/fpga-mgr-test.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fpga/tests/fpga-mgr-test.c`
- Purpose: KUnit verification of FPGA manager sequencing for both contiguous-buffer and scatter-gather programming flows.
- Important symbols: fill constants (`HEADER_FILL`, `IMAGE_FILL`, `HEADER_SIZE`, `IMAGE_SIZE`); `mgr_stats` records state machine states plus call order; fake ops implement `parse_header`, `write_init`, `write`, `write_sg`, `write_complete`, with `skip_header = true`.
- Dependencies/integration: uses `<linux/fpga/fpga-mgr.h>`, scatterlist helpers, and `fpga_mgr_load()`; allocates `fpga_image_info` and `sg_table` through KUnit-managed cleanup wrappers.
- Risks: success-path only; ops deliberately do not fail on content mismatch, so the tests validate manager sequencing more than manager error handling. The SG test uses one SG entry only, so it does not stress multi-segment iteration or boundary behavior.
- Study notes: the strongest value here is the explicit check that manager state transitions align with each callback, and that `write` vs `write_sg` dispatch depends on `img_info` shape.
