## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_cr_defs.h`

This chunk is a register-definition header for Imagination Rogue GPU hardware blocks. It contains only preprocessor constants: register offsets, full register masks, field shifts, clear masks, enable bits, enum-like field values, and alignment metadata. It is intended for low-level DRM driver code that reads, writes, or decodes memory-mapped GPU control registers.

Important symbol groups:

- Performance counter blocks: `ROGUE_CR_USC_PERF_COUNTER_0`, `ROGUE_CR_TORNADO_PERF*`, `ROGUE_CR_TEXAS_PERF*`, `ROGUE_CR_JONES_PERF*`, `ROGUE_CR_BLACKPEARL_PERF*`, `ROGUE_CR_PBE_PERF*`, `ROGUE_CR_SH_PERF*`, and `DPX_CR_*_PERF*`. These define enable bits, clear bits, selector layouts, and 32-bit counter registers.
- Idle/status registers: `ROGUE_CR_JONES_IDLE`, `ROGUE_CR_SLC3_IDLE`, `ROGUE_CR_CLK_STATUS2`, `DPX_CR_BIF_MMU_STATUS`, and outstanding read counters expose block activity or quiescence state.
- OCP bus/interface registers: `ROGUE_CR_OCP_REVINFO`, `ROGUE_CR_OCP_SYSCONFIG`, IRQ raw/status/enable/clear registers, `ROGUE_CR_OCP_IRQ_EVENT`, and debug config/status fields.
- Trust/security controls: `ROGUE_CR_BIF_TRUST`, `ROGUE_CR_BIF_TRUST_DM_*`, and `ROGUE_CR_SYS_BUS_SECURE` define trusted DMA/client bits and secure bus enablement.
- MMU/fault diagnostics: `ROGUE_CR_MMU_CBASE_MAPPING_CONTEXT`, `ROGUE_CR_MMU_CBASE_MAPPING`, `ROGUE_CR_MMU_FAULT_STATUS`, `ROGUE_CR_MMU_FAULT_STATUS_META`, and DPX BIF fault status/request registers encode fault address, context, request ID, page/table level, read/write state, and fault type.
- Cache/SLC3 controls: `ROGUE_CR_SLC3_CTRL_MISC`, `ROGUE_CR_SLC3_SCRAMBLE*`, `ROGUE_CR_SLC3_STATUS`, and `ROGUE_CR_SLC3_FAULT_STOP_STATUS`.
- Context and multicore mapping: `ROGUE_CR_CONTEXT_MAPPING0` through `ROGUE_CR_CONTEXT_MAPPING4`, `ROGUE_CR_MULTICORE_GPU`, `ROGUE_CR_MULTICORE_SYSTEM`, and multicore fragment/geometry/compute control registers.
- Safety/ECC: `ROGUE_CR_ECC_RAM_INIT_KICK`, `ROGUE_CR_ECC_RAM_INIT_DONE`, `ROGUE_CR_SAFETY_EVENT_*__ROGUEXE`, `ROGUE_CR_FAULT_FW_*`, and `ROGUE_CR_MTS_SAFETY_EVENT_ENABLE__ROGUEXE`.

The naming convention is regular: each register has an offset macro and usually a `MASKFULL`; fields use `_SHIFT` and `_CLRMSK`, with `_EN` for single-bit enable/status values. Some fields also provide concrete enum values, such as `ROGUE_CR_CLK_CTRL2_*_{OFF,ON,AUTO}`, `ROGUE_CR_SLC3_CTRL_MISC_ADDR_DECODE_MODE_*`, and `ROGUE_CR_VDM_CONTEXT_STORE_MODE_MODE_*`. Address fields include alignment constants, for example `ROGUE_CR_RPM_SHF_FPL_BASE_ALIGNSIZE 4`, `DPX_CR_BIF_FAULT_BANK_REQ_STATUS_ADDRESS_ALIGNSIZE 16`, and `ROGUE_CR_MMU_CBASE_MAPPING_BASE_ADDR_ALIGNSIZE 4096`.

Dependencies are implicit rather than expressed: this header has no functions, types, includes, or external references visible in the chunk. Its integration role is as ABI-like hardware metadata consumed by C code that performs register access. Any mismatch between these constants and the GPU register specification can cause incorrect hardware programming, broken fault decoding, bad performance counter setup, or security-sensitive misconfiguration.

Risks and study notes:

- Many masks are 64-bit and use `ULL`; call sites must preserve 64-bit arithmetic when composing values.
- Several clear masks are 32-bit-looking constants even for registers with 64-bit masks, so users need to match the access width and field width carefully.
- `_CLRMSK` means “mask with this to clear the field before OR-ing a shifted value”; it is not the field mask itself.
- Some register families repeat the same layout with different offsets. That helps pattern recognition but also makes copy/paste errors hard to spot.
- Safety and trust registers deserve extra care: `ROGUE_CR_BIF_TRUST`, `ROGUE_CR_SYS_BUS_SECURE`, and `ROGUE_CR_SAFETY_EVENT_*` control or report security/fault domains.
- This is a partial view of the header; surrounding include guards, earlier register groups, helper macros, and actual users are not visible here.
