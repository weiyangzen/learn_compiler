# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler_gfx9.asm

Source group: `group-001368-03022a731e19`
Grouped report: `Docs/researches/groups/group-001368-03022a731e19_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler_gfx9.asm`
- Purpose: GFX9-family CWSR trap handler for Vega through later GC 9.x variants. It extends the gfx8 design with richer trap classification, XNACK-aware save paths, SQC-store workarounds, optional ACC VGPR save/restore, and architecture-specific LDS granularity handling.
- Configuration surface: `ASIC_FAMILY` selects `CHIP_VEGAM`, `CHIP_ARCTURUS`, `CHIP_ALDEBARAN`, `CHIP_GC_9_4_3`, or `CHIP_GC_9_5_0`. Core flags/macros are `ACK_SQC_STORE`, `SAVE_AFTER_XNACK_ERROR`, `SINGLE_STEP_MISSED_WORKAROUND`, and `VMEM_MODIFIERS`.
- Important symbols:
  - Trap-routing logic: `L_HALTED`, `L_CHECK_SAVE`, `L_FETCH_2ND_TRAP`, `L_NO_NEXT_TRAP`, `L_SAVE`, `L_RESTORE`.
  - Workaround helpers: `ack_sqc_store_workaround`, `check_if_tcp_store_ok`, `save_and_clear_ib_sts`, `restore_ib_sts`.
  - VGPR helpers: `write_4vgprs_to_mem`, `read_4vgprs_from_mem`, `write_vgpr_to_mem_with_sqc`, `write_vgprs_to_mem_with_sqc`.
  - GFX90a+/Aldebaran helpers: `get_num_arch_vgprs`, `get_num_acc_vgprs`.
- Dependencies: Depends on the same trap/save SPI contract as other generations plus newer GFX9 register meanings, GC 9.5.0 LDS granularity differences, optional ACC VGPR instructions (`v_accvgpr_read`, `v_accvgpr_write`), and generation-dependent VMEM modifier encodings.
- Integration role: This is the transitional implementation between older gfx8 logic and the more feature-gated gfx10+ handlers. It preserves the same overall save-area concept while accommodating XNACK replay state, second-level debug trap enable propagation, and accelerator VGPR files on later SKUs.
- Risks:
  - The code has many per-family behavior forks, especially VGPR count calculation, ACC VGPR presence, LDS restore stride, and VMEM modifiers.
  - The handler stores replay metadata inside otherwise-unused TTMP bits; that implicit packing must stay aligned with restore logic.
  - XNACK failure handling is dual-path: TCP store vs SQC-store fallback. Wrong trap/status interpretation can pick a broken store path.
  - `ack_sqc_store_workaround` inserts waits after scalar stores; removing or misapplying it risks silent corruption under concurrency.
- Study notes: The key deltas from gfx8 are second-level trap sophistication, XNACK-aware state handling, and optional ACC VGPR persistence. The key deltas from gfx10 are older register naming/layout and less abstraction around wave32/wave64/shared-VGPR handling.
