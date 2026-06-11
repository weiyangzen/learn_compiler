# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler_gfx10.asm

Source group: `group-001368-03022a731e19`
Grouped report: `Docs/researches/groups/group-001368-03022a731e19_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler_gfx10.asm`
- Purpose: GFX10/GFX11 wave trap handler for AMD KFD CWSR. It multiplexes ordinary traps versus context-save/restore, saves full wave state to SPI-provided memory, optionally forwards to a second-level trap handler, and restores execution with `s_rfe_b64`.
- Configuration surface: `ASIC_FAMILY` selects Navi10/Sienna Cichlid/Plum Bonito behavior. Major feature flags are `NO_SQC_STORE`, `HAVE_XNACK`, `HAVE_SENDMSG_RTN`, `HAVE_BUFFER_LDS_LOAD`, `SW_SA_TRAP`, `SAVE_AFTER_XNACK_ERROR`, and `SINGLE_STEP_MISSED_WORKAROUND`. These gates materially change memory paths, trap semantics, and restore layout.
- Important symbols:
  - Entry labels: `L_SKIP_RESTORE`, `L_FETCH_2ND_TRAP`, `L_SAVE`, `L_RESTORE`, `L_END_PGM`.
  - Save/restore register aliases: `s_save_*`, `s_restore_*`, especially `s_save_status`, `s_save_trapsts`, `s_restore_status`, `s_restore_trapsts`.
  - Layout helpers: `get_vgpr_size_bytes`, `get_svgpr_size_bytes`, `get_sgpr_size_bytes`, `get_hwreg_size_bytes`, `get_wave_size2`.
  - Serialization helpers: `save_and_clear_ib_sts`, `restore_ib_sts`, `check_if_tcp_store_ok`, `write_vgprs_to_mem_with_sqc_*`.
- Dependencies: Hard-coupled to AMD wave HW registers (`HW_REG_STATUS`, `HW_REG_TRAPSTS`, `HW_REG_MODE`, `HW_REG_GPR_ALLOC`, `HW_REG_LDS_ALLOC`, `HW_REG_IB_STS`, scratch/XNACK registers), SPI trap messaging (`MSG_SAVEWAVE`, `MSG_RTN_SAVE_WAVE`, `MSG_RTN_GET_TMA`), and assembler/preprocessor support for macros/functions/`cpp`.
- Integration role: This is ABI-like microcode for the driver/runtime boundary. It defines the exact save-area ordering for VGPRs, shared VGPRs, SGPRs, HWREGs, LDS, and TTMPs, including debugger-visible compatibility choices such as keeping XNACK layout slots on Sienna Cichlid.
- Risks:
  - Save-area layout is architecture- and feature-conditional; any producer/consumer mismatch corrupts restore.
  - Trap handling prioritization is subtle: non-maskable exceptions, host trap, single-step workaround, and concurrent `SAVECTX` paths are carefully ordered.
  - XNACK/TCP-store handling is fragile; code explicitly works around store failures after XNACK error.
  - Wave32/wave64 and shared-VGPR handling split several loops and offsets; off-by-one or wrong granularity would silently corrupt state.
- Study notes: Read in this order: top feature macros, entry trap-routing logic, `L_SAVE` save-area order, `L_RESTORE` inverse order, then helper functions. The most important invariant is that restore assumes the exact same memory layout built by save.
