# Chunk Research: chunk_dcd456a217b9_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 45036-47453

## Scope

This chunk is a middle slice of the generated DCN 4.2.0 shift/mask header. It defines C preprocessor constants for bitfield shifts and masks in DIO/DIG/VPG/APG/DME/DP display blocks. The range is data-only: it has no functions, structs, enums, runtime expressions, or include-guard boundaries.

The requested range starts inside the `DIG3` TMDS block, covers the complete `dce_dc_dio_dp3_dispdec` block, then covers the `DIG4` VPG/APG/DME/DIG blocks, and begins the `dce_dc_dio_dp4_dispdec` block. It ends inside `DP4_DP_SEC_CNTL2`, so the remaining `DP4_DP_SEC_CNTL2` fields and later DP4 fields are outside this chunk.

There are 2,167 visible `#define` lines and six visible address-block markers. Every definition follows the generated naming convention `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK`.

## APIs And Data Defined

- The public API surface is a large set of generated field constants consumed by AMD display register helper macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `SE_SF`, and `LE_SF`.
- Each field normally has a pair of constants: a bit shift and a bit mask. Examples include `DP3_DP_LINK_CNTL__DP_LINK_STATUS__SHIFT` with `DP3_DP_LINK_CNTL__DP_LINK_STATUS_MASK`, and `DIG4_HDMI_CONTROL__HDMI_DEEP_COLOR_DEPTH__SHIFT` with `DIG4_HDMI_CONTROL__HDMI_DEEP_COLOR_DEPTH_MASK`.
- The leading `DIG3` tail defines TMDS synchronization, TMDS control bits, DC balancer controls, generated TMDS CTL data selection/delay/invert/modulation fields, and `DIG3_DIG_VERSION`.
- The `DP3` block defines field layouts for DisplayPort link/stream controls, pixel format, MSA colorimetry and timing, DPHY training/test/CRC/scrambler/PRBS controls, transfer-unit status, double-buffer controls, secondary data packet controls, generic secondary packet slots, MST/MSE stream allocation tables, MSO controls, metadata transmission, ALPM/auxless ALPM, symbol counters, panel replay tunneling optimization, and fast-training status.
- The `VPG4` block defines generic packet access/data fields, frame-update and immediate-update controls for generic packet slots 0-14, VPG generic status/conflict fields, memory power fields, and indexed ISRC data access fields.
- The `APG4` block defines audio packet generator debug controls and APG memory power state controls.
- The `DME4` block defines metadata engine enable/requestor/stream-type/double-buffer/missed-transmission fields and DME memory power controls.
- The `DIG4` block defines stream encoder/front-end and back-end fields, HDMI metadata and packet controls, HDMI status, ACR CTS/N fields, generic HDMI packet controls for slots 0-14, HDMI double-buffer status, audio stream source selection, TMDS controls, output CRC/test pattern/FIFO fields, and `DIG4_DIG_VERSION`.
- The visible `DP4` block repeats the DP3-style DisplayPort definitions for instance 4 through `DP4_DP_SEC_CNTL2__DP_SEC_GSP1_SEND_ANY_LINE__SHIFT`.

## Control Flow

There is no runtime control flow in this header slice. The control flow impact is indirect through token-pasting register helpers:

1. DCN 4.2.0 source includes `dcn_4_2_0_offset.h` and this matching `dcn_4_2_0_sh_mask.h`.
2. Resource and hardware object setup code builds register-address tables from offset macros, then builds field shift/mask tables from this header.
3. Runtime display code calls helpers such as `REG_UPDATE(HDMI_GENERIC_PACKET_CONTROL0, HDMI_GENERIC0_SEND, value)` or `LE_SF(DP0_DP_DPHY_CNTL, DPHY_FEC_EN, mask_sh)`.
4. Those helpers rely on the generated register/field constants to isolate, shift, and merge the correct bits in MMIO register values.

The visible fields therefore shape display behavior during stream/link encoder setup, HDMI/DP packet scheduling, DisplayPort training, MST/MSO slot allocation, ALPM transitions, metadata transmission, FIFO/reset handling, audio clock-regeneration programming, and debug/status polling.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to modify hardware state in DIG3, DP3, VPG4, APG4, DME4, DIG4, and DP4 blocks.
- Status and acknowledge fields expose hardware state, including DP link training completion/status, stream enable/status, FIFO reset/overflow, DPHY CRC validity and phase errors, MSE allocation status, DP/HDMI packet pending/taken bits, ALPM wakeup/enable state, fast-training completion, VPG conflict status, HDMI active AVMUTE/audio error, and metadata transmission missed flags.
- Control fields program hardware state, including stream enables, pixel format/depth, DP M/N generation, training pattern and DPHY test modes, FEC/scrambler/PRBS controls, secondary packet slot enables and line numbers, HDMI generic packet sends and line references, audio ACR CTS/N values, TMDS symbol/control generation, memory power forcing, and metadata engine enablement.
- Several fields are paired with `*_PENDING`, `*_TAKEN`, `*_ACK`, `*_CLR`, or `*_STATUS` bits. Callers must respect the expected hardware handshake; this file only supplies bit positions.

## Dependencies

- Direct DCN 4.2.0 include users include `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`, `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`.
- `dcn42_resource.c` includes both this mask header and `dcn_4_2_0_offset.h`; its `SR`/`SR_ARR` macros build addresses from generated offsets while field tables rely on these shift/mask names.
- Stream encoder dependencies are visible through register-list and mask-list families such as `SE_DCN35_REG_LIST`, `SE_COMMON_MASK_SH_LIST_DCN35`, and related DCN 4.2 DIO stream encoder code. Those macros expect fields like `HDMI_GENERIC*_SEND`, `HDMI_ACR_*`, `DP_SEC_*`, `DME_CONTROL`, `DIG_FE_*`, and `DIG_FIFO_*`.
- Link encoder dependencies are visible through `LINK_ENCODER_MASK_SH_LIST_DCN35` and related DCN 4.2 link encoder code. It expects DP DPHY, TMDS, link-training, MSE SAT, DP config, and DIG back-end fields that this chunk defines for DP3/DP4/DIG4 instances.
- VPG dependencies are visible through `dcn31_vpg.h`, whose register and mask lists expect VPG generic packet access/data/update/status/memory-power fields matching the VPG4 definitions in this range.
- The matching offset header supplies register addresses; this chunk supplies only field positions and masks. Correct MMIO access requires both headers and the base-offset table in the DCN 4.2 resource context.

## Risks And Invariants

- Exact generated macro names are an ABI-like contract for token-pasting macros. Renaming a register prefix, field name, `__SHIFT` suffix, or `_MASK` suffix can break compilation or silently disconnect a field from its consumer.
- Numeric shift/mask fidelity is critical. A one-bit error can cause register helpers to modify adjacent hardware controls, especially in dense packet-control registers where every bit or nibble represents a different packet slot.
- DP3 and DP4 blocks are intentionally near-duplicates for different hardware instances. Copy/paste or regeneration drift between instance prefixes can compile but program the wrong encoder instance if offsets and fields are mismatched elsewhere.
- Some masks cover multi-bit packed fields, such as generic packet slot nibbles, MSA timing halves, ACR CTS/N values, MSE slot counts, line numbers, and FIFO levels. Callers depend on the mask width as much as the shift value.
- Several status/clear/ack bits share registers with enable/request bits. Incorrect masks can acknowledge interrupts, clear missed-transmission flags, or trigger packet sends unexpectedly.
- HDMI and DP packet controls have double-buffer and pending/taken semantics. Field definitions alone do not enforce sequencing; consumers must still poll or clear the right status bits before reprogramming packet state.
- The visible `DP4_DP_SEC_CNTL2` group is incomplete because the range ends after `DP_SEC_GSP1_SEND_ANY_LINE__SHIFT`. Chunk-local pair validation will falsely report many missing DP4 SEC CNTL2 masks unless it accounts for continuation in the next chunk.
- The range starts at a single `DIG3_TMDS_STEREOSYNC_CTL_SEL` mask line whose matching register comment and shift are above the requested range. Chunk-local completeness checks must treat the `DIG3` opening as a cross-chunk continuation.

## Unresolved Cross-Chunk References

- Earlier lines contain the beginning of `DIG3_TMDS_STEREOSYNC_CTL_SEL` and the rest of the DIG3/VPG3/APG3/DME3 definitions, which are needed to understand the full DIG3 instance.
- Later lines contain the rest of `DP4_DP_SEC_CNTL2`, later DP4 secondary-packet controls, metadata/ALPM/status fields, and subsequent address blocks.
- The corresponding `dcn_4_2_0_offset.h` register offsets and `*_BASE_IDX` values are outside this chunk, so absolute MMIO addresses cannot be resolved here.
- The higher-level DCN 4.2 stream/link encoder implementations decide legal programming order, default values, polling loops, and hardware workarounds; this chunk only exposes raw bit layouts.
- The generated source database for DCN 4.2.0 is not present in the chunk, so semantic meaning beyond field names and nearby consumer patterns remains inferred from naming and existing AMD display code.
