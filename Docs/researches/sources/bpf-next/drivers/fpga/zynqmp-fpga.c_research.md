# Research: sources/bpf-next/drivers/fpga/zynqmp-fpga.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fpga/zynqmp-fpga.c`
- Purpose: ZynqMP FPGA manager using firmware calls for load and status, with an added sysfs `status` attribute.
- Important symbols: `zynqmp_fpga_priv.flags` caches `fpga_image_info.flags`; `write()` allocates coherent memory, copies bitstream, issues `zynqmp_pm_fpga_load()`, and frees; `state()` maps firmware status bit `IXR_FPGA_DONE_MASK` to `FPGA_MGR_STATE_OPERATING`.
- Dependencies/integration: DMA API, ZynqMP firmware API, OF platform driver, and FPGA manager registration with `dev_groups = zynqmp_fpga_groups`.
- Risks: same copy-to-DMA-buffer pattern as Versal; no SG path and limited local validation. `status_show()` returns firmware config status raw as hex, so interpretation is delegated to userspace.
- Study notes: compared with `versal-fpga.c`, this variant preserves incoming manager flags for partial reconfiguration and exposes more status to sysfs.
