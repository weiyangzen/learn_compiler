# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler_gfx8.asm

Source group: `group-001368-03022a731e19`
Grouped report: `Docs/researches/groups/group-001368-03022a731e19_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler_gfx8.asm`
- Purpose: Earlier VI-generation CWSR trap handler. It distinguishes ordinary traps from `SAVECTX`, saves wave state to memory, restores it, and returns with `s_rfe_restore_b64`/`s_rfe_b64` depending on state.
- Configuration surface: This file is much less parameterized than later generations. It is hard-coded for `asic(VI)` and uses fixed register layouts, ATC/MTYPE bits from SPI init, explicit `xnack_mask_lo/hi`, and GFX8-specific trap/status fields.
- Important symbols:
  - Status/trap packing: `SQ_WAVE_STATUS_*`, `SQ_WAVE_TRAPSTS_*`, `SQ_WAVE_IB_STS_*`.
  - Save-area helpers: `write_hwreg_to_mem`, `write_16sgpr_to_mem`, `read_hwreg_from_mem`, `read_16sgpr_from_mem`.
  - Status restore helper: `set_status_without_spi_prio`.
  - Resource setup fields: `S_SAVE_BUF_RSRC_WORD*`, `S_SAVE_SPI_INIT_*`, `S_SAVE_PC_HI_*`.
- Dependencies: Relies on older trap register naming (`HW_REG_STATUS`, `HW_REG_TRAPSTS`, `HW_REG_IB_STS`, `HW_REG_GPR_ALLOC`, `HW_REG_LDS_ALLOC`), VI-specific `sp3` toolchain, and buffer LDS load/store behavior. Memory paths use `glc:1`/`slc:1` VMEM modifiers and `s_set_gpr_idx_on/off`.
- Integration role: This is the oldest visible save/restore implementation and establishes the same broad contract as later files, but with a simpler second-level trap handoff and a more direct encoding of ATC/MTYPE into the save buffer resource descriptor.
- Risks:
  - Several comments flag uncertainty or technical debt: `FIXME` notes around SGPR size bit width, IB_STS fields, VGPR zero possibility, and offset assumptions.
  - Register aliasing is tighter than later files, with explicit conflict comments for `s_save_tmp`, `s_save_alloc_size`, and use of `tma_lo/tma_hi`.
  - LDS save/restore logic rewrites resource descriptor fields mid-flight and depends on first-wave handling encoded via `s_save_exec_hi`.
- Study notes: This is useful as the baseline design. Compared with gfx9+ it has fewer architectural workarounds, less feature gating, and a more compact control-flow split between non-CWSR trap forwarding and CWSR save/restore.
