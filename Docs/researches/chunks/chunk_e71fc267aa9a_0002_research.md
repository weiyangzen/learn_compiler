# Chunk Research: chunk_e71fc267aa9a_0002

Source: `sources/linux/drivers/gpu/drm/imagination/pvr_rogue_cr_defs.h`, lines 4822-6308.

## Scope

This chunk is the tail of `pvr_rogue_cr_defs.h` and contains generated-style register constants, masks, shifts, clear masks, enable bits, alignment metadata, and a few variant-qualified macros. It defines no functions, structs, inline helpers, or local control-flow logic. The chunk also closes the header with `/* clang-format on */` and `#endif /* PVR_ROGUE_CR_DEFS_H */`.

The line range starts inside the USC performance counter section: the corresponding `ROGUE_CR_USC_PERF` and `ROGUE_CR_USC_PERF_SELECT0` setup registers are immediately before this chunk, while only `ROGUE_CR_USC_PERF_COUNTER_0` is included here.

## Macro API Surface

The chunk exports register addresses and bitfield helpers for these main groups:

- Performance monitor blocks: `ROGUE_CR_USC_PERF_COUNTER_0`, `ROGUE_CR_TORNADO_PERF*`, `ROGUE_CR_TEXAS_PERF*`, `ROGUE_CR_JONES_PERF*`, `ROGUE_CR_BLACKPEARL_PERF*`, `ROGUE_CR_PBE_PERF*`, `ROGUE_CR_SH_PERF*`, and DPX performance blocks `DPX_CR_BF_PERF*`, `DPX_CR_BT_PERF*`, `DPX_CR_RT_PERF*`, `DPX_CR_BX_TU_PERF*`.
- Idle/status and debug registers: `ROGUE_CR_JONES_IDLE`, `ROGUE_CR_OCP_DEBUG_CONFIG`, `ROGUE_CR_OCP_DEBUG_STATUS`, `ROGUE_CR_SLC3_STATUS`, `ROGUE_CR_SLC3_IDLE`, and `ROGUE_CR_SLC3_FAULT_STOP_STATUS`.
- OCP bus registers: `ROGUE_CR_OCP_REVINFO`, `ROGUE_CR_OCP_SYSCONFIG`, raw/status/enable/disable interrupt registers `ROGUE_CR_OCP_IRQSTATUS_*` and `ROGUE_CR_OCP_IRQENABLE_*`, and detailed `ROGUE_CR_OCP_IRQ_EVENT` bits.
- Security/trust registers: `ROGUE_CR_BIF_TRUST_DM_TYPE_*`, `ROGUE_CR_BIF_TRUST_DM_MASK`, `ROGUE_CR_BIF_TRUST`, and `ROGUE_CR_SYS_BUS_SECURE`.
- Checksum/debug observability registers: FBA framebuffer checksum registers, SH/RPM/DPX checksum registers, and `DPX_CR_RQ_USC_DEBUG`.
- Additional clock controls: `ROGUE_CR_CLK_CTRL2` and `ROGUE_CR_CLK_STATUS2`, covering `MCU_FBTC`, `VRDM`, `SH`, and `FBA` domains.
- RPM SH free-page-list registers: `ROGUE_CR_RPM_SHF_FPL*` and `ROGUE_CR_RPM_SHG_FPL*`, including base alignment metadata and read/write toggle/offset fields.
- MMU and BIF fault/reporting registers: DPX BIF fault bank registers, `ROGUE_CR_MMU_CBASE_MAPPING_CONTEXT`, `ROGUE_CR_MMU_CBASE_MAPPING`, `ROGUE_CR_MMU_FAULT_STATUS`, and `ROGUE_CR_MMU_FAULT_STATUS_META`.
- SLC3 registers: `ROGUE_CR_SLC3_CTRL_MISC`, scramble registers 1-4, status, idle, and fault stop status.
- Context/multicore/ECC/safety registers: `ROGUE_CR_VDM_CONTEXT_STORE_MODE`, `ROGUE_CR_CONTEXT_MAPPING0` through `4`, BIF outstanding read counters, `ROGUE_CR_MULTICORE_*`, `ROGUE_CR_ECC_RAM_INIT_*`, `ROGUE_CR_SAFETY_EVENT_*__ROGUEXE`, `ROGUE_CR_FAULT_FW_*`, and `ROGUE_CR_MTS_SAFETY_EVENT_ENABLE__ROGUEXE`.

The standard naming pattern is:

- `<REGISTER>` for the MMIO offset.
- `<REGISTER>_MASKFULL` or variant masks such as `<REGISTER>__ROGUEXE__MASKFULL`.
- `<REGISTER>_<FIELD>_SHIFT`, `<REGISTER>_<FIELD>_CLRMSK`, and for boolean/value fields `<REGISTER>_<FIELD>_EN`, `_OFF`, `_ON`, `_AUTO`, or named enumerants.
- `<FIELD>_ALIGNSHIFT` and `<FIELD>_ALIGNSIZE` for encoded address fields such as RPM free-page-list bases, DPX fault request addresses, and MMU CBASE mapping base addresses.

## Control Flow

There is no executable control flow in this chunk. Runtime code is expected to combine these constants with register access helpers from other driver chunks, typically by reading a register, masking/shifting a field, or writing an enable/clear bit.

The only visible ordering-sensitive semantics are implicit in register roles:

- Performance blocks use a control register with `CTRL_ENABLE` and per-counter `CLR_n` bits, one `SELECT0` register with batch/group/bit selectors, then a `COUNTER_0` readout.
- Interrupt and safety groups separate raw/status/enable/clear registers, so consumers must choose the correct address for observing, enabling, disabling, or acknowledging events.
- Clear registers such as `ROGUE_CR_SAFETY_EVENT_CLEAR__ROGUEXE` and `ROGUE_CR_FAULT_FW_CLEAR` are write-side effects, even though this header only exposes them as constants.

## State And Hardware Semantics

The state represented by this chunk spans several hardware subsystems:

- Performance-counter state for USC, Tornado, Texas, Jones, Blackpearl, PBE, SH, and DPX blocks. Most non-Texas/Blackpearl selectors use `MODE_SHIFT 21` and a 5-bit group select mask, while Texas and Blackpearl use `MODE_SHIFT 31` and a 6-bit group select mask. This difference is a correctness-sensitive detail for generic perf-counter code.
- JONES idle state reports per-unit quiescence for TDM, framebuffer CDC/TLA paths, MMU, TLA, Garten, host/system interfaces, tiling, IPP, USCS, PM, CDM, VDM, and BIF.
- OCP registers expose bus revision, standby/idle mode fields, interrupt line state, event causes for target/init channels, and debug handshake/busy/error status.
- BIF trust and `SYS_BUS_SECURE` define security-sensitive access policy bits. `ROGUE_CR_BIF_TRUST_DM_TYPE_*` helper bits appear before the `ROGUE_CR_BIF_TRUST` register and provide a compact DM mask vocabulary.
- Clock state expands the main clock controls from earlier chunks with secondary domains: FBA, SH, VRDM, and MCU_FBTC.
- MMU fault registers encode fault address, context, sideband tag, request ID, translation level, read/write direction, type, and active fault flag. The META variant mirrors the same layout for firmware/meta-side faults.
- SLC3 registers define additional cache configuration, scramble bits, read/write counters, idle sub-blocks, and BIF fault-stop status.
- Context mapping registers map data masters or stack contexts to hardware context IDs; multicore registers describe GPU identity/capabilities and common fragment/geometry/compute dispatch controls.
- Safety registers expose ROGUEXE-only event enable/status/clear bits for page faults, GPU/FW faults, TRP failure, watchdog timeout, safe-compute failure, and CPU page faults. Firmware-fault status/clear registers separately distinguish CPU detect and CPU correct bits.

## Dependencies And Known Consumers

This header depends only on the C preprocessor and integer literal widths. Consumers must include it through the Imagination DRM driver headers that define the register access helpers and feature gates.

Visible in-tree consumers for this chunk include:

- `pvr_device.c` reads `ROGUE_CR_SAFETY_EVENT_STATUS__ROGUEXE`, filters `FAULT_FW` and `WATCHDOG_TIMEOUT`, writes `ROGUE_CR_SAFETY_EVENT_CLEAR__ROGUEXE`, then reads and clears `ROGUE_CR_FAULT_FW_STATUS` / `ROGUE_CR_FAULT_FW_CLEAR`.
- `pvr_fw_startstop.c` writes and reads back `ROGUE_CR_SYS_BUS_SECURE` when the `sys_bus_secure_reset` feature is present, using the read as a write fence before further firmware setup.
- `pvr_rogue_defs.h` derives `ROGUE_CR_CLK_CTRL2_ALL_ON` and `ROGUE_CR_CLK_CTRL2_ALL_AUTO` from `ROGUE_CR_CLK_CTRL2_MASKFULL`.

Most other symbols in this chunk are not referenced by nearby driver sources in the searched subset and appear to be part of the complete hardware register ABI exposed for future features, debug tooling, or generated consistency.

## Risks

- The macros are generated hardware ABI definitions; a wrong address, mask, shift, or suffix width can cause silent MMIO corruption. Many masks above bit 31 correctly use `ULL`; changing them to 32-bit constants would truncate fields.
- Some register names carry variant suffixes such as `__ROGUEXE` and `__SECR__MASKFULL`. Generic code must not assume unsuffixed aliases exist for variant-only registers.
- Performance-counter selectors are superficially repetitive but not identical. Texas and Blackpearl selector layouts differ from Tornado/Jones/PBE/SH/DPX by mode and group-select positions, so shared helpers need per-block metadata rather than string-pattern assumptions.
- `ROGUE_CR_SYS_BUS_SECURE` and `ROGUE_CR_BIF_TRUST` are security-sensitive. Writes outside the documented reset/setup path could disable protections or mark data masters trusted incorrectly.
- Fault and safety clear registers likely clear on write. Accidentally using `_STATUS` masks with the wrong clear address, or clearing unhandled safety bits, could hide actionable hardware faults from firmware or diagnostics.
- The chunk includes the header terminator. Any future insertion after line 6308 would be outside the include guard unless placed before the `#endif`.

## Unresolved Cross-Chunk References

- The start of the USC perf block is in the previous chunk; this chunk only contains `ROGUE_CR_USC_PERF_COUNTER_0`, so full USC perf programming requires `ROGUE_CR_USC_PERF` and `ROGUE_CR_USC_PERF_SELECT0` from earlier lines.
- Register access semantics are outside this file. Callers such as `pvr_cr_read32`, `pvr_cr_write32`, polling helpers, feature gates, and reset flows live in other chunks.
- Main clock control definitions (`ROGUE_CR_CLK_CTRL`, `ROGUE_CR_CLK_STATUS`) and soft-reset masks are earlier in the header, while this chunk adds only `CLK_CTRL2`/`CLK_STATUS2`.
- VDM context store/resume task and status registers appear earlier in the header; this chunk only adds `ROGUE_CR_VDM_CONTEXT_STORE_MODE`.
- Safety-event dispatch uses `ROGUE_CR_EVENT_CLEAR` and `ROGUE_CR_EVENT_CLEAR_SAFETY_EN` from earlier chunks before reaching the ROGUEXE safety status/clear registers defined here.
- The hardware meaning of many block names (`Tornado`, `Texas`, `Jones`, `Blackpearl`, `SLC3`, `DPX`, `MTS`, `TRP`) is not documented in this macro slice and must be resolved from hardware docs or other generated headers.
