## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h`

Partial view of an AMDGPU NBIF 6.1 register bit-mask header. This chunk contains only preprocessor `#define` constants for register field masks, grouped by commented hardware address blocks. It has no functions, types, includes, or executable logic in the visible range.

Purpose: provide C macros naming bit masks for AMD NBIF/BIF hardware registers so driver code can isolate, set, clear, or test fields in 32-bit register values.

Important visible groups:

- `RCC*_STRAP*` masks: PCIe endpoint strap configuration for `DEV0` functions `F0` through `F7` and `DEV1` functions `F0` through `F2`. Fields cover device/revision IDs, function enable, D-state support, MSI/MSI-X, AER/ACS/ATS-like capabilities where present, BAR/aperture sizing, resize BAR, class codes, SR-IOV/VF mapping, doorbell apertures, USB/SATA-specific strap bits, and subsystem/vendor IDs.
- `bif_rst_bif_rst_regblk`: hard/soft/self reset controls, FLR reset controls, D3hot-to-D0 reset handling, reset interrupt status/masks, PF/VF FLR status/masks, D-state target/ack fields, and transaction-idle indicators.
- `bif_misc_bif_misc_regblk`: miscellaneous scratch, interrupt line polarity/enable, outstanding VC allocation, BIFC behavior controls, BME error logs and clear bits, DMA attribute override registers, virtual-wire controls, clock/deep-sleep controls, SMN master controls, performance counters, and selected interrupt vector controls.
- `bif_ras_bif_ras_regblk`: RAS poison/parity detection, error-event/stall controls, RAS interrupt enable, and IOHUB virtual-wire trigger masks.
- `rcc_pfc_*`: PCIe function control masks for LTR latency fields, PME restore state, sticky AER/TLP restore registers, and auxiliary power overrides. Both `amdgfx` and `amdgfxaz` prefixed variants are visible.
- `pciemsix_amdgfx_MSIXTDEC`: MSI-X table vector masks for vectors `0` through `31`, each with low/high message address, message data, and control mask bit.
- `pciemsix_amdgfx_MSIXPDEC`: MSI-X pending bit array mask.
- `syshub_mmreg_ind_syshubind`: Syshub deep-sleep, QoS, WRR weight, clock-gating, transaction-idle, scratch, and high-precision timer masks for SOCCLK/SHUBCLK and DMA clock domains.

Dependencies and integration role: consumers are expected to combine these masks with register addresses and shift definitions from companion generated headers or local register access helpers. The visible macros only encode masks, not shifts or register offsets. Integration is ABI/hardware-contract sensitive: macro names map directly to hardware register fields and should remain stable for driver code that manipulates NBIF PCIe, reset, interrupt, RAS, MSI-X, and syshub behavior.

Risks:

- Values are raw hardware constants; an incorrect mask can silently corrupt adjacent fields.
- Many repeated PF/VF patterns make copy/paste errors hard to spot.
- Some names use unusual prefixes such as `RCCSTRAPRCCSTRAP_` and spelling like `OVERIDE`; these may be generated and should not be “cleaned up” casually because downstream code may depend on exact macro names.
- The chunk starts mid-file, so earlier include guards, shift macros, register offsets, and related definitions are not visible.
- The header ends with `#endif`, implying this is the final file segment.

Study notes: treat this as generated ASIC register metadata. Read it by address block first, then by repeated device/function families. For actual bitfield use, pair each `__MASK` macro with the matching shift macro or helper from the surrounding register header set before writing driver code.
