## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for NBIO 7.2.0 PCIe/BIF port blocks. It contains only preprocessor constants: `__SHIFT` values and matching `_MASK` values for extracting or composing fields in 32-bit MMIO registers.

Important visible symbol families:

- `BIFP5_*`: tail of PCIe port 5 definitions, mostly link control, training, equalization, L1 power substates, hotplug, save/restore, and performance counter fields.
- `BIFP6_*`: beginning of PCIe port 6 definitions under `addressBlock: nbio_pcie0_bifp6_pciedir_p`.
- Register groups include `PCIEP_PORT_CNTL`, `PCIE_TX_*`, `PCIE_RX_*`, `PCIE_ERR_CNTL`, `PCIEP_ERROR_INJECT_*`, `PCIE_LC_*`, `PCIE_LINK_MANAGEMENT_*`, `PCIEP_STRAP_*`, and CCIX-related controls.
- Each field follows the pattern:
  - `REGISTER__FIELD__SHIFT`
  - `REGISTER__FIELD_MASK`
  These are intended to be paired by register access helpers elsewhere.

Dependencies are purely textual/preprocessor-level. This header depends on consumers knowing the register addresses from companion headers and using these masks with AMDGPU/NBIO register read-modify-write helpers. There are no functions, types, includes, or runtime logic visible in this chunk.

Integration role: this file is ABI-adjacent hardware description. Driver code can use these constants to configure PCIe link state, speed negotiation, lane width, equalization, error injection/reporting, flow-control credits, LTR thresholds, hotplug signaling, and power-management behavior for specific BIF ports. The repeated `BIFP5`/`BIFP6` layout suggests per-port register blocks with largely identical field maps.

Risks and gotchas:

- A wrong mask or shift directly corrupts hardware programming; there is no type checking.
- Some names include repeated `MASK_MASK`, for example `BIFP6_PCIE_LINK_MANAGEMENT_MASK__LINK_SPEED_UPDATE_MASK_MASK`; this appears intentional from register/field naming, but is easy to misread.
- Several fields occupy high bits such as `0x80000000L`; consumers should use unsigned-width-safe operations to avoid signed promotion surprises.
- This chunk begins and ends mid-file, so guard macros, includes, earlier `BIFP5` definitions, and later `BIFP6` fields are not visible.
- Error injection fields are present and should be used only by controlled diagnostics paths.

Study notes: treat this as register metadata, not algorithmic code. The useful reading strategy is to group by register prefix, then compare port instances for identical layouts. For driver changes, verify both the address macro and this shift/mask macro come from the same ASIC/IP version and port block.
