# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_sh_mask.h/chunk-b17473563cfd-00001-of-00002_research.md` |
| 2 | 262144-329343 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_sh_mask.h/chunk-b17473563cfd-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b17473563cfd-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_sh_mask.h`

**Purpose:** This is a C preprocessor hardware register bitfield header for AMD SMU 7.1.0. It defines `*_MASK` and `*__SHIFT` constants used to extract or compose fields inside 32-bit SMU, clock, power-management, thermal, fan, GPIO, fuse, and DPM table registers. The visible chunk contains no executable code, structs, enums, or functions.

**Important symbols/configuration:** The header guard is `SMU_7_1_0_SH_MASK_H`. Naming follows `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. Major groups visible include indirect SMC access registers (`SMC_IND_INDEX`, `SMC_IND_DATA`, indexed variants 0-7), clock controls (`CG_DCLK_CNTL`, `CG_VCLK_CNTL`, `CG_ECLK_CNTL`, `CG_ACLK_CNTL`, `CG_SPLL_FUNC_CNTL*`, `SPLL_CNTL_MODE`), GPIO pad control/status/interrupt masks, reset/RCU/fuse fields, firmware and SMU status fields, very large `DPM_TABLE_*` layouts, memory timing/register tables, fan tables, soft-register tables, PM fuse tables, SMU PM status slots 0-127, thermal control/status fields, and general power-management fields.

**Dependencies:** This file has no visible includes and depends only on the C preprocessor. Consumers are expected to combine these masks and shifts with register read/write helpers elsewhere. Many fields are full-width `0xffffffff` with shift `0`, while packed table fields use byte, word, or bit-level masks.

**Integration role:** It acts as an ABI-like contract between driver code and SMU 7.1.0 hardware/register-table layouts. The `DPM_TABLE_*`, `MCARB_DRAM_TIMING_TABLE_*`, `MC_REGISTERS_TABLE_*`, `FAN_TABLE_*`, and `SOFT_REGISTERS_TABLE_*` constants encode firmware-facing table packing, so they are relevant to binary/firmware communication as well as MMIO register manipulation.

**Risks:** Values are hardware-specific magic constants; any incorrect mask/shift can silently program the wrong bits. Repeated pattern blocks such as DPM levels, UVD/VCE/ACP/SAMU levels, thermal monitor channels, and PM status indices are error-prone to regenerate or edit manually. Packed fields with similarly named masks, including reserved/padding fields, should not be repurposed without matching hardware documentation.

**Study notes:** Treat this as generated register documentation rather than hand-written logic. When following driver behavior, search for these macro names in call sites to see which registers are actually programmed. Pay special attention to write sequencing fields such as PLL update/change bits, SMC message/response registers, DPM table packing, thermal interrupt masks, and fan control fields because those are where incorrect bit operations are most likely to affect runtime hardware state.

### Chunk 2: `chunk-b17473563cfd-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_sh_mask.h`

This chunk is a generated-style hardware register bitfield header for AMD SMU 7.1.0. It defines C preprocessor constants mapping register fields to `*_MASK` and `*__SHIFT` values, used by driver code to compose, extract, and update 32-bit MMIO/register values.

Purpose:
- Provides symbolic masks and shifts for SMU power-management, clock-gating, deep-sleep, ROM, and profile-index registers.
- Contains no executable code, types, functions, or inline helpers in this chunk.
- Ends the include guard with `#endif /* SMU_7_1_0_SH_MASK_H */`, so this is the tail of the header.

Important symbols/configuration:
- `GENERAL_PWRMGT__*`: general power-management fields such as GPU counter clock/off controls, ACPI D3 voltage ID, dynamic spread spectrum, and spare fields.
- `CNB_PWRMGT_CNTL__*`: northbridge/GNB power-management control bits, including slow mode, forced NB power state, and DPM enable.
- `SCLK_PWRMGT_CNTL__*`: system/gfx clock power-management bits for dynamic power down, clock force/request/off states, ACPI clock-off behavior, light sleep, voltage update, PM interrupts, and voltage-change mode.
- `TARGET_AND_CURRENT_PROFILE_INDEX__*` and `_1__*`: packed current/target indices for power states, MCLK, SCLK, LCLK, VDDCI, MVDD, VDDC, and PCIe.
- `CG_FREQ_TRAN_VOTING_0` through `_7`: repeated frequency-throttling vote enable fields for hardware blocks such as BIF, HDP, ROM, IH, PDMA, ACP, SDMA, UVD, VCE, display/audio, SAM, GRBM instances 0-15, and RLC.
- `SCLK_DEEP_SLEEP_CNTL*` / `LCLK_DEEP_SLEEP_CNTL*`: deep-sleep divisors, hysteresis, enable bits, and masks for busy/idle signals from SMU, memory controller, BIF, UVD, VCE, RLC, HDP, ROM, PCIe/L1/L2/ORB paths, etc.
- `LCAC_*`: low-current/activity counter style control and override fields for `SX0`, `MC0`-`MC3`, and `CPL`, with enable, threshold, block ID, signal ID, override select, and override value fields.
- `ROM_*`: ROM indirect access, ROM control/status, index/data/start, software command/status/control, and `ROM_SW_DATA_1` through `ROM_SW_DATA_64` full-width data registers.
- Full-register fields use `0xffffffff` masks and shift `0x0`.

Dependencies:
- This chunk has no direct includes or external symbols visible.
- It depends on downstream code using matching register address definitions elsewhere; this file only defines field encodings, not register offsets.
- The naming convention implies pairing with ASIC register access macros/helpers in AMDGPU/DRM code, but those helpers are not visible in the chunk.

Integration role:
- Driver code can safely avoid magic constants by using these macros when reading/writing SMU 7.1.0 registers.
- The `MASK`/`SHIFT` pairs are suitable for common patterns like `(value & FIELD_MASK) >> FIELD_SHIFT` and `(field << FIELD_SHIFT) & FIELD_MASK`.
- Because these constants describe hardware ABI, correctness matters for binary-level behavior even though the file itself is compile-time-only C preprocessor data.

Risks:
- Any incorrect mask or shift can silently program the wrong hardware bit, especially dangerous for power, voltage, clock, and ROM access controls.
- Repeated blocks such as `CG_FREQ_TRAN_VOTING_0` through `_7` and `ROM_SW_DATA_1` through `_64` are mechanically regular; copy/generation errors would be hard to notice in review.
- Some names contain doubled `MASK`, e.g. `SCLK_DEEP_SLEEP_CNTL__SCLK_RUNNING_MASK_MASK`; this appears to encode a field literally named `*_MASK`, but consumers must use the exact generated symbol.
- Reserved and spare fields are exposed as macros; writing them without hardware guidance could cause undefined device behavior.

Study notes:
- Treat this as hardware register metadata, not ordinary configuration.
- Focus on register families: power management, throttling votes, deep sleep, LCAC counters, and ROM access.
- When tracing usage, search for these exact macro prefixes alongside register address names from the companion SMU 7.1.0 headers.
