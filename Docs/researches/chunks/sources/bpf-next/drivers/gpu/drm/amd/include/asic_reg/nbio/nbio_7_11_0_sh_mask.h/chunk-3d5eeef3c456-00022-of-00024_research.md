## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

Partial chunk of a generated AMDGPU ASIC register bitfield header. It contains C preprocessor constants for NBIO/NBIF 7.11.0 register field shifts and masks, with no functions, types, includes, or executable logic visible. The dominant pattern is:

- `REGISTER__FIELD__SHIFT` gives the bit offset.
- `REGISTER__FIELD_MASK` gives the field mask as a 32-bit hex literal with `L` suffix.

Purpose: provide symbolic access to hardware MMIO register fields for AMD GPU NBIO/NBIF blocks. Driver code can use these constants to compose, extract, or modify register values without hard-coded bit positions.

Important visible register groups:

- `DEV2_PF*_FLR_RST_CTRL`, `BIF_DEV2_PF*_DSTATE_VALUE`, `DEV2_PF*_D3HOTD0_RST_CTRL`: per-function reset and PCI power-state fields for device 2 physical functions. These cover FLR grace mode/timeouts, dummy response status, D-state target/ack values, and D3hot-to-D0 reset behavior.
- `BIF_PORT*_DSTATE_VALUE`: port-level D-state target/ack fields.
- `nbio_nbif0_bif_misc_bif_misc_regblk`: broad NBIF miscellaneous controls, including interrupt polarity/enable, outstanding VC allocation, BIFC misc controls, LC timers, BME error logging, DMA attribute overrides, PASID controls, SDP controls, perf counters, power gating, clock gating, deep sleep, virtual wire controls, timeout detection, and pool credit allocation.
- `BIFC_DMA_ATTR_OVERRIDE_DEV{0,1,2}_F*_F*`: repeated two-function packed fields for IDO/RO/SNR overrides and block-level behavior. These are dense 2-bit fields packed across a 32-bit register.
- `SMN_MST_*` and `SMN_MST_EP_*`: SMN master behavior toggles for zero-byte-enable reads/writes, posted masking, multi-transaction-ID disable, and error response data handling, split by upstream/downstream and endpoint device/PF.
- `SION_*`: SION decoder traffic shaping/credit registers. Most visible fields are full-width `0xFFFFFFFFL` low/high halves for burst targets, time slots, and pool credit allocation across client lanes `CL0` through `CL2`.
- `BIFL_RAS_*`: RAS central/leaf controls and status fields for error event detection, poison/parity handling, egress stall propagation, interrupt enables, and IOHUB virtual-wire interrupt trigger.
- `RCC_DWN*` and `RCC_EP*`: downstream/root-complex and endpoint PCIe control fields for error reporting, LTR handling, FLR timeout behavior, hidden config decode, link notifications, and interrupt status/control.

Dependencies are implicit: this header is only useful when included by AMDGPU/NBIO driver code that knows the corresponding register addresses, read/write helpers, and field update macros. This chunk provides masks/shifts only; it does not define register offsets or accessors.

Integration role: ABI-adjacent hardware description for kernel driver register programming. Correctness depends on exact correspondence with silicon register layout. The repeated per-device/per-function naming makes it suitable for low-level initialization, reset handling, SR-IOV/PF/VF paths, power management, RAS handling, and performance counter setup.

Risks:

- Bitfield constants are fragile: a wrong mask or shift silently writes the wrong hardware bits.
- Many fields are duplicated across devices/functions; copy-generation errors would be hard to catch by inspection.
- Several fields control error reporting, FLR, power gating, PASID checks, and interrupt behavior; misuse can cause hangs, masked hardware errors, or broken reset/power transitions.
- Some names appear mechanically generated and include quirks such as `OVERIDE` spelling and doubled suffixes like `GMI_RDSIZED_REQATTR_MASK_MASK`; consumers must use the exact generated names.

Study notes:

- Treat this as generated hardware metadata, not hand-authored logic.
- Read alongside the matching register-offset header for `nbio_7_11_0`; masks alone do not identify MMIO addresses.
- For field manipulation, prefer existing AMDGPU macros/helpers rather than manual shifts.
- The visible chunk is partial: it starts mid-definition and ends mid-register at `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS`, so do not assume completeness of the file or register block.
