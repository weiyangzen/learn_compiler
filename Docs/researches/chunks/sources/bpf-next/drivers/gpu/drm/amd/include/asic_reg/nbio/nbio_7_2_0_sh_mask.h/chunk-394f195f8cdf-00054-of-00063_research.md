## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

Partial header chunk containing AMD NBIO 7.2.0 register field shift and mask macros for BIF/PCIe configuration space. The visible region is entirely preprocessor definitions, with no functions or data structures. It maps named hardware register fields to bit positions and masks for root-complex style PCI/PCIe configuration blocks.

Important symbol families include `BIF_CFG_DEV1_RC1_*` and `BIF_CFG_DEV2_RC1_*`. The chunk finishes a large `DEV1_RC1` section, then starts `addressBlock: nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` and defines the parallel `DEV2_RC1` register layout. Most macros follow the pattern:

`REGISTER__FIELD__SHIFT`
`REGISTER__FIELD_MASK`

Visible register groups cover PCI command/status, bridge window configuration, power management, PCIe capabilities, link control/status, slot/root control, MSI, subsystem IDs, vendor-specific capabilities, virtual channel resources, device serial number, AER/error reporting, ACS, data link feature, 16 GT/s PHY/equalization, and lane margining.

Dependencies are implicit: this header is meant to be included by AMDGPU/NBIO register access code that already knows register addresses and uses these shift/mask constants to extract or compose bitfields. The `L` suffix on constants makes them long integer constants, and consumers must combine them with correctly sized register values.

Integration role is ABI/binary-tooling relevant because these constants encode hardware register layouts. Any mismatch in bit shifts or masks can cause incorrect PCIe link configuration, interrupt/MSI programming, AER handling, power management, ACS policy, or lane equalization/margining behavior.

Risks:
- This appears generated or hardware-spec-derived; manual edits are high risk.
- `DEV1_RC1` and `DEV2_RC1` definitions are largely duplicated with only the device index changed, so copy-generation errors would be hard to notice by inspection.
- Some fields are named `RESERVED`; consumers should avoid writing nonzero values unless the hardware specification explicitly allows it.
- Error status/mask/severity fields have similar names such as `*_MASK__SHIFT` and `*_MASK_MASK`, which is easy to misuse.
- The provided chunk is truncated at the end after `#d`, so the final `BIF_CFG_DEV2_RC1_PCIE_LANE_14_EQUALIZATION_CNTL` block and any following definitions are incomplete in this view.

Study notes:
- Treat each `*_MASK` as the raw bit mask and each `*_SHIFT` as the amount to shift field values before masking.
- The chunk mirrors PCIe capability structures: link caps/control/status, slot/root control, MSI, AER, ACS, VC, equalization, and margining.
- Per-lane repeated blocks cover lanes 0-15 for 8 GT/s equalization, 16 GT/s equalization, and margining control/status.
- For research, compare paired status/control/mask/severity groups carefully; identical bit positions can mean different semantics depending on register type.
