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
