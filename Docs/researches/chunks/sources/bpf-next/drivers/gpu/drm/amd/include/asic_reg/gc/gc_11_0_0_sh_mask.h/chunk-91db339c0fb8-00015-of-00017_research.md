## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 11.0.0. It contains only preprocessor constants, mostly `__SHIFT` and `_MASK` pairs, used by driver code to compose, extract, and test fields in 32-bit MMIO registers. No functions, structs, includes, or runtime logic are visible here.

Important register groups visible:

- `RLC_SPP_*`: shader/power/profiling related fields, including SPP status, private-level counters, stall/reset controls, CAM access, global shader IDs, and doorbell data.
- `RLC_RLCP_*` and `RLC_XT_*`: doorbell range/control/status/data fields and Xtensa/LX6 core control/status/interrupt registers.
- Residency counters: `RLC_POWER_RESIDENCY_*`, `RLC_CLK_RESIDENCY_*`, `RLC_DS_RESIDENCY_*`, `RLC_ULV_RESIDENCY_*`, `RLC_PCC_RESIDENCY_*`, and `RLC_GENERAL_RESIDENCY_*`, with common `RESET`, `ENABLE`, ACK, overflow, event, and reference counter fields.
- Interrupt handling: `RLC_GFX_IH_*`, `RLC_RLCS_*_INT_*`, `RLC_SPM_INT_*`, `RLC_CP_EOF_INT`, spare interrupt registers, and SDMA interrupt status/info controls.
- Power/clock gating: `RLC_MEM_SLP_CNTL`, `RLC_RLCS_CGCG_*`, `RLC_RLCS_*_DS_CNTL`, many `CGTT_*_CLK_CTRL`, `SQ_*_CLK_CTRL`, `TA_CGTT_CTRL`, `CB_CGTT_SCLK_CTRL`, and `ICG_*` override masks.
- Firmware/boot/IMU interfaces: `RLC_IMU_BOOTLOAD_*`, `RLC_IMU_RESET_VECTOR`, `RLC_RLCS_BOOTLOAD_*`, `RLC_RLCS_IMU_*`, and RLC/IMU message toggle/status/register RAM access fields.
- Virtualization/control paths: `RLC_RLCV_*`, `RLC_SMU_*`, `RLC_SAFE_MODE`, `RLC_RLCS_IOV_*`, and PF/VF decode block fields.

The visible address block comments partition the constants into hardware register spaces: `gc_rlcsdec`, `gc_pfvfdec_rlc`, and `gc_pwrdec`. These comments are important study anchors because the macro names alone are dense; the block labels indicate whether a field belongs to RLC secure/decode, PF/VF-visible RLC registers, or power/clock-control registers.

Dependencies are implicit rather than explicit. Consumers are expected to include this header alongside matching register-offset headers and use the masks with AMDGPU register access helpers. The constants assume 32-bit register values and conventional AMD bitfield operations: `(value & MASK) >> SHIFT` for reads and `(field << SHIFT) & MASK` for writes.

Risks and maintenance notes:

- This file is ABI/hardware-contract sensitive. A wrong shift or mask can program the wrong hardware bit, causing hangs, failed bootload, interrupt loss, or incorrect power-gating behavior.
- Many masks include reserved bits. Driver code should avoid writing reserved fields unless hardware documentation requires preserved values.
- Several registers use repeated layouts with small differences, such as `RLC_GPM_STAT` versus `RLC_RLCS_GPM_STAT`, and `RLC_RLCV_SAFE_MODE` versus `RLC_SMU_SAFE_MODE`; copy/paste errors are easy.
- The chunk begins mid-definition and ends mid-register, so the full header context, include guard, generated provenance, and remaining fields are not visible.
- Some field names preserve hardware spelling/capitalization quirks, e.g. `DYMANIC_WGP_STATUS_CHANGED` and `CMP_power_status`; consumers must use exact macro names.

Study notes: treat this header as a hardware register map, not algorithmic code. Learn it by register subsystem: RLC/SPP profiling, doorbells, interrupts, residency counters, boot/IMU messaging, and clock/power gating. When tracing driver behavior, pair these masks with the corresponding register-address header and search for the exact macro names in register read/write call sites.
