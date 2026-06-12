# Chunk Research: chunk_cb5f4afa34b1_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 22137-24355

## Scope

This chunk is a middle slice of the generated DCN 3.5.0 shift/mask header. It contains C preprocessor constants for register bitfield shifts and masks, not executable code. Every visible API item is a `#define` whose name follows the generated pattern `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK`.

The range starts inside the `OTG1_OTG_CRC_SIG_RED_GREEN_MASK` register: the red-field shift for that register is outside this chunk, while the green-field shift and both masks are visible. It then finishes the tail of the OTG1 mask block, covers the full OTG2 output timing generator mask block, covers most of the OTG3 output timing generator mask block, and ends inside `DC_I2C_READ_REQUEST_INTERRUPT`, after only the DDC1 read-request masks are visible.

After OTG3, the chunk also defines shared display timing, OPTC, ODM memory-power, perfmon15, and DC I2C controller fields.

## APIs And Data Defined

- The public API surface is a generated macro table for DCN 3.5.0 register fields. Consumers include this header to pass field shifts and masks into AMD display register update helpers.
- Shift macros encode the starting bit position of a field, for example `OTG2_OTG_CONTROL__OTG_MASTER_EN__SHIFT 0x0`, `OTG3_OTG_GLOBAL_CONTROL2__DCCG_VUPDATE_MODE__SHIFT 0x1f`, and `DC_I2C_CONTROL__DC_I2C_TRANSACTION_COUNT__SHIFT 0x14`.
- Mask macros encode the bitfield mask in the register word, for example `OTG2_OTG_STATUS__OTG_V_UPDATE_MASK 0x00000008L`, `ODM_MEM_PWR_CTRL__ODM_MEM7_PWR_FORCE_MASK 0x30000000L`, and `DC_I2C_DATA__DC_I2C_INDEX_WRITE_MASK 0x80000000L`.
- The visible OTG1 tail includes CRC signature masks, static-screen control, 3D structure control, global swap lock and GSL windows, master/global update controls, DRR timing status/ranges, M_CONST DTO phase/modulo, DSC start position, pipe update status, and spare register fields.
- OTG2 appears as a complete repeated timing-generator field set: horizontal and vertical timing, min/max/mid vertical total and dynamic refresh rate controls, trigger A/B controls, force-count and force-vsync controls, stereo/interlace/status/readback counters, snapshot and interrupt controls, update locks and double-buffer status, vertical interrupt windows, CRC controls/data, static-screen controls, global sync/update controls, GSL, DRR, DTO, DSC, pipe update, and spare fields.
- OTG3 appears with the same repeated structure as OTG2 through `OTG3_OTG_SPARE_REGISTER`, covering timing, triggers, status counters, interrupts, CRCs, static screen, global sync/update, GSL, DRR, DTO, DSC, and pipe-update fields.
- Shared post-OTG fields include `GSL_SOURCE_SELECT` for ready-source and timing-sync selection, `OPTC_CLOCK_CONTROL` for display clock gating/test-clock state, `ODM_MEM_PWR_CTRL`/`ODM_MEM_PWR_CTRL3`/`ODM_MEM_PWR_STATUS` for ODM memory power modes and states, and `OPTC_MISC_SPARE_REGISTER`.
- `DC_PERFMON15_*` defines a performance monitor block: counter control selectors, counter state/selection bits for counters 0-7, perfmon run/count-off control, counter interrupt status/ack bits, current value low/high fields, and read selectors.
- `DC_I2C_*` defines the display I2C engine field API: control, arbitration, interrupt control, software status, DDC1-DDC5 hardware status, DDC1-DDC5 speed/setup, four transaction descriptors, indexed data buffer access, EDID detect control, and the beginning of read-request interrupt fields.

## Control Flow

There is no runtime control flow in this chunk. The control flow is generated indirectly when display driver code composes register read/modify/write operations with these macros.

The typical consuming flow is:

1. A DCN 3.5.0 implementation includes this `dcn_3_5_0_sh_mask.h` header together with the matching offset header.
2. Register tables or helper macros select a register name and field name, using token-pasted `__SHIFT` and `_MASK` constants.
3. Register update helpers shift a field value by the `__SHIFT` amount, mask it with the `_MASK` value, and merge it into the MMIO register word.
4. Hardware state changes when those computed writes target OTG, OPTC, ODM, perfmon, or DC I2C registers.

Within the hardware behavior modeled by the fields, visible control relationships include OTG enable/disable and clock/reset sequencing, update-lock and double-buffer commit timing, interrupt mask/status/ack/clear paths, DRR event and vertical-total update handling, trigger A/B edge detection and manual trigger paths, CRC capture and pending status, GSL sync windows, and I2C transaction start/stop/count plus arbitration and interrupt completion.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Its constants define the bit layout used to mutate hardware MMIO state in consumers.
- OTG state represented in this chunk includes timing totals and blank/sync windows, master enable state, interlace/stereo state, live status counters, frame/vblank/hblank state, vertical interrupt status, CRC result fields, static screen detection, update-lock state, GSL sync status, DRR update status, DSC start position, and pipe update pending flags.
- Shared OPTC/ODM fields affect display clock gating and ODM memory power state when programmed by consumers.
- Perfmon15 fields affect counter event selection, start/stop gating, count-off interrupt behavior, current counter values, and interrupt acknowledgement.
- DC I2C fields affect DDC channel selection, software/hardware transfer ownership, abort/reset behavior, transaction descriptors, data-buffer index/data access, EDID detect timing, DDC speed/setup, and completion/read-request interrupt state.
- Several fields are write-one or clear/ack style by naming convention, such as `*_CLEAR`, `*_ACK`, and `*_INT_STATUS`; incorrect use can lose interrupts or leave stale status pending.

## Dependencies

- This header is meaningful only with the matching DCN 3.5.0 register offset header, which supplies the addresses for the registers whose fields are described here.
- Consumers depend on AMD display register helpers that accept shift/mask pairs, commonly through generated register-field tables and macros in the DRM AMD display code.
- OTG field consumers are expected in output timing generator, OPTC, IRQ, DRR, CRC, global sync lock, stereo/interlace, DSC positioning, and pipe update paths.
- DC I2C fields depend on the display DDC/I2C engine code that arbitrates software and firmware/hardware ownership, schedules transaction descriptors, reads/writes the indexed data buffer, and handles EDID-detect/read-request interrupts.
- Perfmon15 fields depend on display performance-monitor code that selects events, controls run windows, reads counter values, and acknowledges counter interrupts.
- Numeric values are generated ASIC contract data; correctness depends on AMD's register database/generator rather than local derivation.

## Risks And Invariants

- Exact macro names are part of the API. Token-pasting consumers will fail to compile if register names, field names, or suffixes are changed.
- Shift and mask values must stay paired. A matching name with a wrong numeric value can compile cleanly while programming the wrong bits.
- Repeated OTG1/OTG2/OTG3 register blocks are intentionally similar but instance-specific. Copying an OTG2 field into OTG3, or vice versa, can produce silent wrong-instance programming.
- Many fields are single-bit control/status/ack bits packed beside multi-bit selectors. A wrong mask width can corrupt adjacent control bits, especially in interrupt, update-lock, GSL, DRR, and I2C arbitration registers.
- Fields ending in `_MASK_MASK`, such as `DC_I2C_READ_REQUEST_INTERRUPT__DC_I2C_DDC1_READ_REQUEST_MASK_MASK`, are not duplicate suffix mistakes in this generated style: the register field itself is named `..._MASK`, and the macro suffix adds the mask role.
- This chunk begins and ends inside register definitions. Chunk-local validation will falsely report missing paired macros for the first `OTG1_OTG_CRC_SIG_RED_GREEN_MASK` field and the later `DC_I2C_READ_REQUEST_INTERRUPT` DDC2-DDCVGA masks unless adjacent chunks are considered.
- Hardware status and interrupt fields are volatile by nature. Consumers must not treat values represented by these masks as stable cached state.
- ODM memory-power and clock-gating fields are sensitive to sequencing. Incorrect programming could leave display blocks inaccessible or incorrectly powered during active scanout.
- DC I2C transaction count, data-buffer index, start/stop, stop-on-NACK, and arbitration fields are tightly coupled; a wrong field definition can cause EDID/DDC hangs, partial reads, or conflicts with firmware-owned transfers.

## Unresolved Cross-Chunk References

- Lines before 22137 contain the missing beginning of `OTG1_OTG_CRC_SIG_RED_GREEN_MASK`, including at least `OTG_CRC_SIG_RED_MASK__SHIFT`, and earlier OTG1 definitions.
- Lines after 24355 contain the remaining masks for `DC_I2C_READ_REQUEST_INTERRUPT`, including DDC2-DDC6/DDCVGA read-request masks and likely the final ack-enable/int-type masks.
- The surrounding file contains additional register-field blocks not visible here, so full generated-header consistency cannot be established from this chunk alone.
- The matching offset header and register access code are outside this chunk; this report cannot verify absolute MMIO addresses or the concrete call sites that use these field macros.
- Hardware semantics for selector enumerations are not encoded here. Values for fields such as trigger source selection, GSL timing sync selection, DRR average-frame mode, I2C DDC select, and perfmon event/read selectors must be resolved from register documentation or consuming code.
