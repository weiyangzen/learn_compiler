# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler_gfx12.asm

Source group: `group-001368-03022a731e19`
Grouped report: `Docs/researches/groups/group-001368-03022a731e19_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler_gfx12.asm`
- Purpose: GFX12 trap handler with a newer wave-state model. It performs the same CWSR save/restore job as earlier generations but adds explicit barrier-state preservation, newer register names, optional instruction fixup, banked-VGPR handling, and 57-bit address support.
- Configuration surface: `ASIC_FAMILY` chooses `CHIP_GFX12` vs `CHIP_GC_12_0_3`. Key flags are `HAVE_XNACK`, `HAVE_57BIT_ADDRESS`, `HAVE_BANKED_VGPRS`, `NUM_NAMED_BARRIERS`, `HAVE_CLUSTER_BARRIER`, `CLUSTER_BARRIER_SERIALIZE_WORKAROUND`, `RELAXED_SCHEDULING_IN_TRAP`, `HAVE_INSTRUCTION_FIXUP`, `WAVE32_ONLY`, and `SAVE_TTMPS_IN_SGPR_BLOCK`.
- Important symbols:
  - New state registers: `HW_REG_WAVE_STATE_PRIV`, `HW_REG_WAVE_EXCP_FLAG_PRIV`, `HW_REG_WAVE_TRAP_CTRL`, `HW_REG_WAVE_SCHED_MODE`, `HW_REG_WAVE_XNACK_STATE_PRIV`.
  - Barrier helpers: `wait_trap_barriers`, `restore_barrier_signal_count`.
  - Trap-state helpers: `save_and_clear_xnack_state_priv`, `restore_xnack_state_priv`, `restore_sched_mode`, `fixup_instruction`.
  - Addressing macros: `ADDRESS_HI32_NUM_BITS`, `ADDRESS_HI32_MASK`.
- Dependencies: Uses newer ISA features and message forms like `s_sendmsg_rtn_b64`, `s_wait_idle`, `s_get_barrier_state`, `s_barrier_signal[_isfirst]`, cluster barrier message return, and scope-qualified global loads/stores. It depends on hardware barrier semantics in addition to ordinary wave save/restore registers.
- Integration role: This file is the GFX12-specific implementation of the same driver contract, but the contract expands to include workgroup/named/cluster barrier state and, on newer parts, scheduler mode and VGPR bank-selection state. It preserves cross-version compatibility for second-level trap handlers by moving saved scheduler bits into return `ttmp1`.
- Risks:
  - Barrier-state correctness is central: save/restore has first-wave-only and group/cluster-only branches, plus a serialization workaround for user cluster barriers.
  - `fixup_instruction` is complex and instruction-encoding-sensitive; it parses multiple VALU families to detect a following `S_SET_VGPR_MSB`.
  - TTMP storage location changes with `SAVE_TTMPS_IN_SGPR_BLOCK`; layout consumers must match the per-ASIC placement.
  - Banked VGPR support saves mode bits in `s_save_pc_hi`; any mismatch during restore would redirect later VGPR accesses.
- Study notes: Compared with gfx10, the main conceptual changes are renamed wave-private registers, barrier persistence, and instruction-fixup logic. The save area is no longer just registers/LDS/VGPRs; it also captures barrier state and sometimes scheduler state.
