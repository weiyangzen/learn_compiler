## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 6.1. It defines `#define` constants for register field shifts and masks, used by driver code to compose, extract, and update MMIO/config-space register values without hard-coded bit positions.

Important symbol patterns are consistent: each field has `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Covered blocks include PCIe/link control (`PCIE_LC_SPEED_CNTL`, `PCIE_LC_CNTL2`), RCC/PF/SR-IOV controls, BIF doorbell and ring-buffer controls, BACO power controls, MSI-X vector table fields, GDC doorbell ranges, Syshub clock/deep-sleep/QoS controls, SION credit/time-slot registers, reset controls, RAS leaf controls, and PCI/PCIe config-space fields for `BIF_CFG_DEV0_SWDS1_*`.

Dependencies are implicit C preprocessor use only. This file provides constants to other AMDGPU C code; it contains no functions, types, includes, or runtime logic in the visible chunk. It depends on exact hardware register layout matching NBIO 6.1 silicon documentation/generated register databases.

Integration role: this is ABI/binary-tooling-relevant because masks and shifts directly determine hardware programming. The constants likely feed read-modify-write helpers in AMDGPU NBIO/BIF/SR-IOV, interrupt, reset, doorbell, PCIe capability, power-management, and RAS paths.

Risks:
- A wrong mask/shift silently programs the wrong hardware bit, causing PCIe link, doorbell, interrupt, reset, power, or virtualization failures.
- Many fields are duplicated across indexed instances (`GDC1_*`, `SION_CL0..CL5`, `SYSHUB_*CL*`), so copy-generation errors are plausible.
- Some masks use `L` suffix and vary between 8/16/32-bit-looking fields; callers must avoid truncation/sign assumptions.
- This is a partial chunk, starting mid-file and ending mid-define, so header guards, include context, and complete final macro definitions are not visible.

Study notes:
- Treat this as data, not behavior: understand consumers by searching for register names such as `BIF_DOORBELL_CNTL`, `BACO_CNTL`, `RCC_BUS_CNTL`, or `SHUB_PF0_VF_FLR_RST`.
- Group related fields by subsystem: BIF for PCIe/doorbells, RCC for root/config control, GDC/SYSHUB/SION for fabric/interconnect control, RAS for error handling.
- For modifying code using these macros, prefer existing register helper patterns and preserve read-modify-write semantics around reserved bits.
