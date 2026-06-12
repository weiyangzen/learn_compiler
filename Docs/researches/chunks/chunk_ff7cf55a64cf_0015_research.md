# Chunk Research: chunk_ff7cf55a64cf_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 35339-37806

## Scope

This chunk is a generated-style DCN 4.2.0 shift/mask header slice. It defines C preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used by AMD display code to pack, update, poll, and decode hardware register fields.

The range is data-only preprocessor content. It has no functions, structs, enums, branches, loops, direct MMIO access, or local runtime state. It contains the tail of the `OTG1_OTG_3D_STRUCTURE_CONTROL` field group, the end of the OTG1 timing-generator block, complete visible OTG2 and OTG3 timing-generator/misc blocks, the OPTC misc block, a DC perfmon15 block, and the beginning of the DIO DDC/I2C block. It ends mid-register at `DC_I2C_DDC2_SPEED`.

Visible address-block comments divide the content into:

- End of `dce_dc_optc_otg1_dispdec`, from `OTG1_OTG_3D_STRUCTURE_CONTROL` tail through OTG1 GSL, master-update, DRR, DTO, request, pipe-update, pstate, encryption, and spare-register fields.
- `dce_dc_optc_otg2_dispdec`, covering OTG2 horizontal/vertical timing, trigger, status, snapshot, interrupt, update-lock, double-buffer, vertical-interrupt, CRC, static-screen, 3D, GSL, global-sync, master-update, DRR, DTO, request, pipe-update, pstate, encryption, and spare fields.
- `dce_dc_optc_otg3_dispdec`, repeating the same OTG timing-generator field families for instance 3.
- `dce_dc_optc_optc_misc_dispdec`, covering GSL source selection, OPTC DLPC/clock control, ODM memory power control/status, and a misc spare register.
- `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec`, covering DC perfmon15 counter control, state, interrupt/ack, value, and readback fields.
- Start of `dce_dc_dio_dout_i2c_dispdec`, covering common DC I2C control/arbitration/interrupt/status fields, DDC1-DDC5 hardware status, DDC1 speed/setup, and most of DDC2 speed.

## APIs And Data Defined

- The exposed API is a flat set of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- OTG1 tail fields include 3D structure frame count masks, GSL vsync-gap configuration/status, master-update mode/lock controls, clock enable/gating/reset/status bits, vstartup/vupdate/vready timing parameters, global sync interrupt/status fields, GSL windows, vupdate keepout, global update-lock controls, DRR timing interrupt/status, DRR vtotal ranges, DTO phase/modulo, request mode, pipe-update pending status, pstate keepout, encryption level, and spare bits.
- OTG2 and OTG3 each define the full visible per-instance timing-generator register family. Major field groups include horizontal total/blank/sync and timing divide controls; vertical total/min/max/mid, DRR selection, stop count, blank/sync, nominal vsync interrupt, and force-lock controls; trigger A/B source/pipe/polarity/edge/delay/clear fields; force-count-now fields; stereo/interlace controls and status; pixel readback; live status and counters; snapshot controls and frame/position capture; interrupt masks and types; update locks and double-buffer pending bits; vertical interrupt 0/1/2 line and status/clear/type fields; CRC enables, window controls, signature data, readbacks, and one-shot pending bits; static-screen controls; 3D structure controls; GSL/global-sync/master-update controls; DRR state; DTO state; request mode; pipe-update status; pstate; encryption; and spare registers.
- OPTC misc macros define source routing for GSL ready and timing-sync signals (`GSL_SOURCE_SELECT`), DLPC snapshot muxing, OPTC clock gate/status/test clock controls, and ODM memory power force/disable/status fields for memories 0 through 7.
- Perfmon15 macros define counter event selection, counted-value source/type, increment/run/active/restart/interrupt controls, counter state selectors for counters 0 through 7, perfmon run state/report count, count-off interrupt controls, interrupt status/ack bits for counters 0 through 7, high/low value fields, and read selectors.
- DC I2C macros define command-engine control (`GO`, soft reset, send reset, SW status reset, DDC select, transaction count, debug ref select), arbitration between SW/DMCU users, interrupt status/ack/mask bits for software and DDC1-DDC6/DDCVGA hardware completion, software transfer status/error/NACK bits, DDC1-DDC5 hardware status and EDID-detect state, DDC1 speed/setup timing/enables, and the beginning of DDC2 speed fields.

## Control Flow

There is no local control flow. These macros influence runtime control flow only after consumers paste register and field names into register helper tables.

The typical consuming flow is:

1. DCN 4.2 code includes the matching offset header and this `dcn_4_2_0_sh_mask.h` header.
2. Register-list macros such as `SF(...)`, `I2C_SF(...)`, `SR(...)`, and `SRI(...)` name a register and field.
3. Token-pasting expands those names into the `__SHIFT` and `_MASK` constants in this file.
4. Runtime helpers such as `REG_UPDATE`, `REG_GET`, `REG_SET`, and related table-driven accessors use the constants to manipulate MMIO fields.

Visible consumers include `sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn42/dcn42_optc.h`, which loads many OTG and GSL fields through `SF(...)`, and `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.h`, which loads I2C fields through `I2C_SF(...)`. Runtime code then uses those tables for display timing setup, global swap lock, CRC capture, interrupts, and DDC/I2C transfers.

## State And Data Effects

- The chunk itself is immutable compile-time data and has no side effects.
- The constants describe mutable hardware state in OTG timing generators 1-3, OPTC misc, DC perfmon15, and DIO I2C/DDC logic.
- OTG state represented here includes programmed timing boundaries, active/blank/sync status, frame/vblank/hv counters, interlace/stereo state, force-vsync and trigger events, snapshot state, update-lock and double-buffer pending state, static-screen detection, DRR timing state, DTO values, pstate keepout state, encryption requirement, and CRC data.
- Global synchronization state represented here includes GSL source selection, GSL windows, vsync-gap detection, global/master update locks, vstartup/vupdate/vready events and interrupt status/clear controls, and digitizer update position/field/eye selection.
- Perfmon state represented here includes event selection, run/count-off controls, counter state, counter interrupt status/ack, and 48-bit-style value readback split across high/low fields.
- I2C/DDC state represented here includes the selected DDC line, transaction count, software command start/reset state, arbitration request/done flags, hardware/software completion interrupts, software errors such as timeout/abort/NACK/buffer overflow, EDID-detect status for several DDC engines, and DDC timing/setup values.

## Dependencies

- This file supplies field masks and shifts only. The matching address and base-index definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`, outside this chunk.
- Direct include users for this exact header include DCN 4.2 resource, IRQ, GPIO, clock-manager, and DMUB code, such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`.
- `dcn42_optc.h` depends on OTG/GSL/CRC/global-control field names matching its `SF(...)` table entries. Although that table often names `OTG0_*` macros directly, the same layout is repeated by instance-specific OTG1/OTG2/OTG3 macro families in this chunk for offset-table instancing and IRQ/resource tables.
- `dce_i2c_hw.h` depends on the common I2C field names exposed here through `I2C_COMMON_MASK_SH_LIST_*`, especially `DC_I2C_CONTROL`, `DC_I2C_ARBITRATION`, `DC_I2C_SW_STATUS`, `DC_I2C_DDC1_SPEED`, and `DC_I2C_DDC1_SETUP`.
- IRQ service code depends on the vertical interrupt and vupdate/no-lock status fields being numerically correct for source-id handling and interrupt acknowledgement.
- Nearby generated DCN headers contain similar macro families, but the values here are the DCN 4.2.0 contract and should not be inferred from older ASIC generations.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong mask or shift can still compile but cause the driver to write, poll, clear, or acknowledge the wrong hardware bits.
- Each shift and mask pair must agree on field width and low bit. Multi-bit fields such as line counts, vtotal ranges, GSL windows, CRC window coordinates, perfmon event selectors, DDC prescale, and transaction counts are especially sensitive.
- Token-pasted names are API surface. Renaming register prefixes, field names, `_MASK`, or `__SHIFT` suffixes breaks compile-time table initialization.
- Repetition across OTG2 and OTG3 is intentional. Instance prefixes must not be collapsed or copied across the wrong OTG instance, because the same field layout controls different timing-generator hardware.
- Several fields are handshake or event bits (`*_CLEAR`, `*_ACK`, `*_PENDING`, `*_OCCURRED`, `*_INT_STATUS`, `*_MASK`, `*_REQ`, `*_DONE`). Incorrect masks can produce stuck waits, lost interrupts, accidental write-one-to-clear acknowledgements, or missed I2C completion/error handling.
- `DC_I2C_INTERRUPT_CONTROL` has fields named `*_MASK_MASK` because the hardware field is named `*_MASK` and the generated suffix is also `_MASK`. This is ugly but intentional API spelling for token-pasted consumers.
- `OTG*_OTG_DRR_CONTOL2` appears misspelled as `CONTOL2` rather than `CONTROL2`. That spelling is part of the generated register name and must remain consistent with offset and consumer macros.
- Full-register masks such as `0xFFFFFFFFL` describe 32-bit payload/readback fields; narrowing or sign-changing them would affect helper packing on 32-bit and 64-bit builds.
- The file is generated-style hardware definition data. Manual sorting, deduplication, or cosmetic cleanup is risky because apparent repetition often maps to separate hardware instances.

## Unresolved Cross-Chunk References

- Lines before 35339 contain the beginning of `OTG1_OTG_3D_STRUCTURE_CONTROL`, including earlier `__SHIFT` definitions for fields whose masks continue at the start of this chunk.
- Lines after 37806 contain the remaining `DC_I2C_DDC2_SPEED` mask, subsequent DDC2 setup/status fields, and likely additional DDC/I2C transaction/data/timebase definitions needed for a complete I2C engine view.
- Register offsets, base indexes, reset values, access types, and reserved-bit semantics are not present in this shift/mask chunk and must be resolved from `dcn_4_2_0_offset.h`, ASIC register specifications, or consuming driver code.
- Valid enumerated values for fields such as trigger source select, GSL ready source, perfmon event select, I2C DDC select, interrupt type, stereo/interlace modes, and pstate/encryption levels are not documented in this header slice.
- The actual per-instance mapping between generic register-table entries and OTG1/OTG2/OTG3 names is assembled in resource and OPTC code outside this chunk.
