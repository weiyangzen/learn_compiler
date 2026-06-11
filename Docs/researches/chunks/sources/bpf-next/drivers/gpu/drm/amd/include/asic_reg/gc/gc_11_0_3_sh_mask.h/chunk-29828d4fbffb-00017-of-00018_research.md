## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

Partial generated-style AMD GPU register bitfield header for GC 11.0.3. This chunk defines `#define` constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. It contains no functions, structs, includes, or executable logic in the visible region.

Purpose: provide low-level bit positions and masks for programming or decoding AMD graphics-core registers in kernel driver code. The visible sections are organized by `addressBlock` comments, including `gc_pfvfdec_rlc`, `gc_pwrdec`, `gc_pspdec`, and `gc_gfx_imu_gfx_imudec`.

Important symbols/configuration:
- RLC/RLCS control and status fields: `RLC_RLCS_GCR_STATUS`, `RLC_RLCS_UTCL2_CNTL`, IMU/RLC message registers, RAM access toggles, SDMA interrupt status/info, IH control/status.
- RLC safe mode/SPM/CSIB/CP interrupt fields: `RLC_SAFE_MODE`, `RLC_SPM_*`, `RLC_CSIB_*`, `RLC_CP_*`, spare interrupt registers.
- Power/clock-gating controls: many `CGTT_*`, `ICG_*`, `GFX_ICG_*`, `SQ_*`, `TA_CGTT_CTRL`, `CB_CGTT_SCLK_CTRL`, `DB_CGTT_CLK_CTRL_0`; these expose delay, hysteresis, soft stall, soft override, perf/debug, and clock override bits.
- PSP/security/virtualization fields: `CPG_PSP_DEBUG`, `CPC_PSP_DEBUG`, `GRBM_IOV_ERROR_FIFO`, `GRBM_SEC_CNTL`, CAM remap fields, `RLC_FWL_FIRST_VIOL_ADDR`.
- GFX IMU mailbox/control surface: `GFX_IMU_C2PMSG_0` through `GFX_IMU_C2PMSG_47`, access-control fields, RLC command/data/mutex/status, SOC request/data/address, telemetry, scratch registers, interrupt controller masks/levels/edges/priorities/status, IH metadata, clock/doorbell/DPM/reset controls.
- The chunk ends mid-definition at `GFX_IMU_RLC_RAM_INDEX__INDEX__SHIFT`, so the file continues beyond this excerpt.

Dependencies: visible code depends only on the C preprocessor. The constants are intended to be consumed by driver C code or other register headers that compose register values with shifts and masks. No local helper macros are visible in this chunk.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code uses these constants to read, write, pack, and unpack 32-bit MMIO register fields for AMD GPU initialization, power management, virtualization/security handling, interrupt routing, firmware/IMU communication, and diagnostics.

Risks:
- Any wrong mask or shift can silently program the wrong hardware bit, causing hangs, power-management faults, bad interrupt routing, or security/virtualization misconfiguration.
- Many masks cover high bits such as `0x80000000L`; consumers should use unsigned-width-safe operations to avoid signed promotion surprises.
- Reserved fields are explicitly named in many registers; writers should avoid modifying them unless hardware docs require it.
- The repeated generated pattern makes manual edits risky; changes should be regenerated or cross-checked against authoritative register specs.

Study notes:
- Read each register as a 32-bit layout: `*_SHIFT` gives the low bit, `*_MASK` gives the field span.
- Common recurring fields are `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE*`, `REG_OVERRIDE`, and `PERFMON_*`, mostly tied to clock-gating behavior.
- IMU/RLC communication uses data registers plus mutex/toggle/status fields, so consumers likely need ordered handshakes rather than independent writes.
- Interrupt controller registers are flat 32-bit bitmaps for mask, level, edge, and status, while priority registers pack four 8-bit priorities per word.
