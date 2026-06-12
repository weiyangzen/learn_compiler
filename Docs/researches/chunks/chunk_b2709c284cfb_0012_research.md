# Chunk Research: chunk_b2709c284cfb_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 24344-26561

## Overview

This chunk is a generated-style register field definition segment for AMD DCN 3.5.1 display hardware. It contains only C preprocessor constants, all in the form:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The constants describe bit positions and bit masks for display I/O, HPD, perfmon, DP AUX, and initial VPG0 registers. There are no functions, structs, branches, loops, or runtime side effects in this chunk. Its "API" is the macro namespace consumed by AMD display register access code elsewhere.

## APIs and Macro Surface

The visible macro surface is organized by hardware register name. Major groups in this line range are:

- `DC_I2C_READ_REQUEST_INTERRUPT` tail masks for DDC4, DDC5, DDC6, DDCVGA, read-request ACK enable, and interrupt type.
- `DIO_SCRATCH0` through `DIO_SCRATCH7`, each exposing full 32-bit scratch register masks.
- DIO status/control registers:
  - `DIO_DP_ALPM_WAKEUP_INTERRUPT_STATUS`
  - `DIO_MEM_PWR_STATUS`
  - `DIO_MEM_PWR_CTRL`
  - `DIO_MEM_PWR_CTRL2`
  - `DIO_POWER_MANAGEMENT_CNTL`
  - `DIO_HDMI_RXSTATUS_TIMER_CONTROL`
- Link encoder routing registers `DIO_LINKA_CNTL` through `DIO_LINKF_CNTL`, each defining `ENC_TYPE_SEL`, `HPO_HDMI_ENC_SEL`, and `HPO_DP_ENC_SEL`.
- Hot-plug detect register groups `HPD0` through `HPD4`:
  - `DC_HPD_INT_STATUS`
  - `DC_HPD_INT_CONTROL`
  - `DC_HPD_CONTROL`
  - `DC_HPD_FAST_TRAIN_CNTL`
  - `DC_HPD_TOGGLE_FILT_CNTL`
- `DC_PERFMON16_*` counter and perfmon fields:
  - `PERFCOUNTER_CNTL`
  - `PERFCOUNTER_CNTL2`
  - `PERFCOUNTER_STATE`
  - `PERFMON_CNTL`
  - `PERFMON_CNTL2`
  - `PERFMON_CVALUE_INT_MISC`
  - `PERFMON_CVALUE_LOW`
  - `PERFMON_HI`
  - `PERFMON_LOW`
- Repeated DP AUX register field sets for `DP_AUX0` through `DP_AUX4`:
  - `AUX_CONTROL`
  - `AUX_SW_CONTROL`
  - `AUX_ARB_CONTROL`
  - `AUX_INTERRUPT_CONTROL`
  - `AUX_SW_STATUS`
  - `AUX_LS_STATUS`
  - `AUX_SW_DATA`
  - `AUX_LS_DATA`
  - `AUX_DPHY_TX_REF_CONTROL`
  - `AUX_DPHY_TX_CONTROL`
  - `AUX_DPHY_RX_CONTROL0`
  - `AUX_DPHY_RX_CONTROL1`
  - `AUX_DPHY_TX_STATUS`
  - `AUX_DPHY_RX_STATUS`
  - `AUX_GTC_SYNC_CONTROL`
  - `AUX_GTC_SYNC_ERROR_CONTROL`
  - `AUX_GTC_SYNC_CONTROLLER_STATUS`
  - `AUX_GTC_SYNC_STATUS`
  - `AUX_PHY_WAKE_CNTL`
- Initial VPG0 fields:
  - `VPG_GENERIC_PACKET_ACCESS_CTRL`
  - `VPG_GENERIC_PACKET_DATA`
  - `VPG_GSP_FRAME_UPDATE_CTRL`
  - `VPG_GSP_IMMEDIATE_UPDATE_CTRL`
  - `VPG_GENERIC_STATUS`
  - `VPG_MEM_PWR`
  - `VPG_ISRC1_2_ACCESS_CTRL`
  - `VPG_ISRC1_2_DATA`
  - `VPG_MPEG_INFO0`
  - partial `VPG_MPEG_INFO1`

These macros are compile-time constants, so their direct consumers likely use them through AMD DC register helper macros such as field get/set/update patterns. This chunk itself does not define those helper APIs.

## Control Flow

There is no executable control flow in this chunk. Logical hardware flows implied by the field names include:

- I2C/DDC read-request interrupt handling: occurred/int/ack/mask bits for DDC channels and global ACK/int-type control.
- DIO power-management sequencing: memory power state observation, light-sleep disable/force bits, and power-management reset/busy-off controls.
- Link routing: per-link selection among encoder types and HPO HDMI/DP encoder indices.
- HPD event handling: sense/status polling, interrupt polarity/enables, ACK bits, RX interrupt handling, connection/RX timers, fast-train delays, and toggle-filter delays.
- Perfmon operation: event selection, counter run/stop selection, counter state selection, interrupt status/ACK fields, counter values, and read selection.
- DP AUX transactions: software-triggered AUX command flow, arbitration between software and DMCU access, interrupt ACK/masking, link-service status, data/index windows, DPHY timing/status, GTC sync control/status/error reporting, and AUX PHY wake signaling.
- VPG generic packet updates: indexed packet data writes, frame/immediate update request and pending bits, conflict status/clear, memory light sleep, ISRC data windows, and MPEG info packet payload fields.

These flows are inferred from register field names only; the actual sequencing and polling behavior is outside this header chunk.

## State

The chunk models hardware register state through bitfields but stores no software state. Relevant hardware state categories include:

- Interrupt state: DDC read-request, HPD, AUX software/link-service/GTC sync, and perfmon counter interrupts.
- Acknowledgement bits: DDC read request ACK, HPD INT/RX ACK, AUX done/error ACKs, perfmon counter ACKs, VPG conflict clear, and update pending bits.
- Power state: DIO I2C/DP memory power state and VPG GSP memory power state, plus light-sleep disable/force controls.
- Link and PHY state: DIO link encoder selections, HPD sense/delayed sense, AUX TX/RX DPHY active/state/half-symbol periods, AUX PHY wake pending/ACK.
- Data windows: AUX SW/LS data byte and index fields, VPG generic packet data bytes, VPG ISRC data bytes, and MPEG info packet fields.
- Performance state: DC perfmon event selection, counter state fields for eight counters, counter values, run enable start/stop selection, and counter interrupt state.

Because the masks and shifts are generated constants, correctness depends on exact agreement with the DCN 3.5.1 register specification.

## Dependencies

Visible dependencies are naming and structural dependencies, not C include dependencies:

- The constants depend on matching register address definitions in adjacent generated headers, commonly `*_offset.h` or similarly named ASIC register headers for DCN 3.5.1.
- Runtime use depends on AMD DRM display code that combines these masks/shifts with register addresses and read/modify/write helpers.
- Repeated channel families (`HPD0`-`HPD4`, `DP_AUX0`-`DP_AUX4`, `DIO_LINKA`-`DIO_LINKF`) imply external indexing tables or macros that map logical links/connectors/AUX engines to the correct register-name prefix.
- Field semantics depend on the hardware/firmware contract for DCN 3.5.1, including DMCU arbitration on AUX registers and display core interrupt handling.
- Some fields expose reserved or spare names such as `SPARE_0` and `SPARE_1`; callers should treat them according to the hardware spec rather than infer behavior from this file alone.

## Risks and Edge Cases

- Chunk boundary risk at the start: lines 24344-24360 contain only the tail mask definitions for `DC_I2C_READ_REQUEST_INTERRUPT`; the corresponding earlier shift macros and lower DDC masks are in the previous chunk.
- Chunk boundary risk at the end: line 26561 stops at `VPG0_VPG_MPEG_INFO1__VPG_MPEG_INFO_FR_MASK`; `VPG_MPEG_INFO_UPDATE_MASK` and subsequent AFMT/VPG fields continue in the next chunk.
- Since this is a generated hardware header, a one-bit mask or shift error can silently cause writes to the wrong hardware field. There is no local type checking or range checking.
- Several field names include `MASK` as part of the field name and also end in `_MASK`, for example `AUX_SW_DONE_MASK_MASK` and `DC_I2C_DDC*_READ_REQUEST_MASK_MASK`. Search and code-generation tools must distinguish "field named MASK" from the generated mask suffix.
- Some aliases intentionally share the same bit position and mask, such as `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`, and similarly for DMCU AUX request bits. Deduplication tools must not treat these as accidental duplicates without checking semantics.
- Interrupt ACK and status fields often share the same register but different bits. Callers must avoid broad writes that inadvertently clear ACK-sensitive or write-one-to-clear fields.
- Per-instance repeated blocks are mostly identical, but consumers should not assume all instances exist on every ASIC configuration without checking higher-level capability tables.
- Hex constants use an `L` suffix and are 32-bit register masks. Code that casts through signed integer types could mishandle high-bit masks such as `0x80000000L` on platforms where `long` width/sign assumptions differ.

## Unresolved Cross-Chunk References

- Previous chunk should provide the beginning of `DC_I2C_READ_REQUEST_INTERRUPT`, including DDC1-DDC4 shift fields and earlier masks that this chunk continues.
- Previous chunks likely define preceding DIO/I2C register families and may include the register address macros consumed together with these shift/mask macros.
- Next chunk should continue `VPG0_VPG_MPEG_INFO1` with the missing update mask and then proceed into AFMT0 audio/video packet fields visible immediately after line 26561.
- Later chunks likely repeat VPG/AFMT definitions for additional instances beyond VPG0/AFMT0.
- Consumers that map `DP_AUXn` or `HPDn` instances to physical connectors are outside this chunk and must be researched in AMD DC link/AUX/HPD source files.
