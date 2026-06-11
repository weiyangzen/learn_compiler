## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

This chunk is a generated-style AMD NBIO 7.11.0 register field header. It defines C preprocessor constants for bit shifts and masks, not executable logic. The visible content is a partial middle/end slice of the file and begins mid-definition, so the first visible line is incomplete at the chunk boundary.

Important symbol families are grouped by register/address block comments:

- `RCC_EP_DEV0_1_*` and `RCC_EP_DEV0_2_*`: endpoint PCIe control/status fields for interrupts, error handling, RX/TX behavior, requester IDs, LTR, DPA, PME, hidden config decode, and link-control placeholders.
- `RCC_DWN_DEV0_2_*` / `RCC_DWNP_DEV0_2_*`: downstream-port PCIe control, config, error, RX, and LTR message fields.
- `BIF_BX0_*` and `BIF_BX1_*`: BIF block fields for indirect PCIe/MM access, BIOS/SBIOS scratch registers, interrupt controls, reset/link training, coherency/flush behavior, doorbells, BACO power controls, ring-buffer control, address LUTs, MMIO CAM remaps, and pad controls.
- `BIF_BX_PF0_*` and `BIF_BX_PF1_*`: PF-scoped MM index/data, BME status, doorbell self-ring aperture, HDP coherency flush/invalidate controls, GPU HDP flush request/done bitmaps, mailbox buffers/control, and VMHV mailbox fields.
- `RCC_STRAP1_*` / `RCC_STRAP2_*`: strap fields for device ID, revision IDs, function enable, legacy type, and D-state support.
- `GDC0_*` and `GDC1_*`: GDC doorbell ranges, doorbell fence enables, queue arbitration, ATDMA/S2A arbitration, 64-bit doorbell support disable bits, and NBIF doorbell status.

Dependencies are implicit: consumers must include this header alongside the matching register-offset/address header and use these `__SHIFT`/`_MASK` constants with MMIO read/modify/write helpers. The visible chunk has no includes, structs, enums, functions, or compile-time guards.

Integration role: this file is ABI/hardware-contract glue for the AMDGPU kernel driver. It lets C code address individual hardware register fields by symbolic names instead of raw literals. Correctness depends on exact mask/shift values matching the ASIC register specification.

Risks and gotchas:

- Do not hand-edit casually; repeated `BX0`/`BX1`, `PF0`/`PF1`, `GDC0`/`GDC1`, and `DEV0_1`/`DEV0_2` sections are easy to desynchronize.
- Some comments name registers with no visible field defines, e.g. `*_PCIE_LC_SPEED_CNTL` and `*_BIF_ATOMIC_ERR_LOG`; consumers may still rely on address definitions elsewhere.
- Several masks use high bits such as `0x80000000L`; use unsigned-aware register helpers to avoid signedness surprises in expressions.
- The visible `RCC_EP_DEV0_2` area contains `RCC_EP_DEV0_1_PCIE_F1_DPA_SUBSTATE_PWR_ALLOC_*` names, which may be intentional generator output or a naming inconsistency. Treat as hardware-spec-derived unless verified against the full generated source.
- Field names encode semantics: `_DIS`, `_EN`, `_CLR`, `_STATUS`, `_REQ`, and `_DONE` often imply side effects or polling protocols in calling code, but this header itself does not define those behaviors.

Study notes: read this as a map of NBIO/BIF/GDC capabilities: PCIe error reporting, power management via BACO/DPA/LTR/PME, virtualization/mailbox/PF-VF surfaces, HDP coherency, doorbell routing, and ring-buffer interrupt support. The useful unit of understanding is the register block comment plus its shift/mask pair set.
