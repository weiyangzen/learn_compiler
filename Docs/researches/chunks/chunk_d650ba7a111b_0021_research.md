# Chunk Research: chunk_d650ba7a111b_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 48791-51197

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header slice. It contains only C preprocessor constants for hardware register fields: 2,162 visible `#define` directives plus register and address-block comments. There are no functions, structs, enums, storage definitions, include directives, or executable statements in this line range.

The range starts inside `BIF_GFX_DRV_VPU_RST`, with the final visible shift and the mask macros for that register, then covers reset, interrupt, D-state, RAS, SION decoder, and the start of PCI configuration-space field definitions. It ends inside `BIF_CFG_DEV0_EPF0_0_PCIE_VC0_RESOURCE_CNTL`, before the final `VC_ENABLE` mask for that register.

## APIs And Macro Surface

The exported API is the macro namespace consumed by NBIO and AMDGPU register helpers. Each field normally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for the field, usually as a 32-bit long literal.

Major macro groups in this chunk include:

- Reset control: tail of `BIF_GFX_DRV_VPU_RST`, `BIF_RST_MISC_CTRL`, `BIF_RST_MISC_CTRL2`, `BIF_RST_MISC_CTRL3`, `SELF_SOFT_RST_2`, per-device/per-function `DEV[0-2]_PF[0-7]_FLR_RST_CTRL`, `BIF_PF_FLR_RST`, and `DEV[0-2]_PF[0-7]_D3HOTD0_RST_CTRL`.
- Interrupt status and masks: `BIF_INST_RESET_INTR_STS/MASK`, `BIF_PF_FLR_INTR_STS/MASK`, `BIF_D3HOTD0_INTR_STS/MASK`, `BIF_POWER_INTR_STS/MASK`, and `BIF_PF_DSTATE_INTR_STS/MASK`.
- D-state value fields: `BIF_DEV[0-2]_PF[0-7]_DSTATE_VALUE` and `BIF_PORT[0-2]_DSTATE_VALUE`.
- RAS register block `nbio_nbif0_bif_ras_bif_ras_regblk`: central control/status, four leaf control/status groups, IOHUB interrupt control, and a VWR-from-IOHUB full-register field.
- SION decoder block `nbio_nbif0_nbif_sion_SIONDEC`: client 0-2 read response, write response, request burst target/time slot, request/data/read-response/write-response credit allocation registers, plus `SION_CNTL_REG0/1`.
- PCI config block `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`: Dev0 endpoint function 0 standard config fields, PCIe capabilities, power management, MSI/MSI-X, vendor-specific enhanced capability, and the beginning of virtual-channel capability/resource fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order:

1. Finish the visible `BIF_GFX_DRV_VPU_RST` field definitions from the previous chunk.
2. Define reset policy, FLR, D3hot-to-D0 reset, D-state, and interrupt status/mask fields for devices 0-2 and functions 0-7.
3. Switch to the BIF RAS address block and define central/leaf RAS control and status fields.
4. Switch to the SION decoder address block and define traffic shaping or credit-allocation fields for clients 0-2.
5. Switch to the Dev0 EPF0 PCI config address block and define standard PCI/PCIe configuration-space fields through part of VC0 resource control.

Runtime behavior is controlled by consumers elsewhere that include this header, combine these masks with companion register address macros, and perform MMIO or config-space register reads/writes.

## State And Data Model

The chunk describes hardware register layout state, not software-owned mutable state.

- Reset fields model PF/VF configuration and private resets, sticky reset behavior, FLR exception reset handling, soft reset enables, grace modes/timeouts, link-reset timers, and dummy response status handling.
- Interrupt fields split hardware events by reset type, PF FLR, D3hot-to-D0 transitions, power-state changes, and PF D-state changes. Status and mask families intentionally mirror each other.
- D-state fields expose current or programmed PCI power-management D-state values and valid bits for multiple devices, PFs, and ports.
- RAS fields expose central enable/status and per-leaf error injection, multiple-error, parity/XOR-error, poison, and bad-TLP/non-fatal/fatal status style fields.
- SION fields expose full-register burst-target, time-slot, and pool-credit allocation values plus control bits in `SION_CNTL_REG0/1`.
- Dev0 EPF0 PCI config fields expose standard PCI IDs, command/status bits, BARs, ROM/capability pointers, PM capability/status, PCIe device/link capability/control/status, MSI/MSI-X address/data/mask/pending fields, vendor-specific capability headers, and virtual-channel capability/resource controls.

Most fields are paired single-bit or contiguous multi-bit masks. Full-register payloads use `0xFFFFFFFFL`; high-bit controls use masks such as `0x80000000L`, and 16-bit config-space fields use shorter masks such as `0xFFFFL`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes this header directly for NBIO 7.2 register-field definitions.
- The companion register-address definitions are outside this chunk, typically in the matching NBIO 7.2.0 offset/header files. This `_sh_mask` slice provides field positions only, not MMIO offsets.
- Consumers rely on exact generated macro names for token-pasting register helpers and direct bit manipulation. A name mismatch or missing shift/mask half is usually a compile-time error only when that specific field is referenced.
- Semantics such as read/write permissions, write-one-to-clear behavior, reset defaults, sticky status lifetime, and hardware side effects come from the NBIO hardware spec and consuming driver code, not from this header.

## Risks And Invariants

- Numeric fidelity is the central invariant. Incorrect masks or shifts can silently program the wrong hardware bits while leaving C code syntactically valid.
- The repeated `DEV[0-2]_PF[0-7]` patterns are easy to misread. A copied field with the wrong device or PF prefix would compile but affect the wrong function's reset, FLR, D3hot/D0, or D-state behavior.
- Status and mask families are structurally similar but semantically different. Swapping `*_INTR_STS` and `*_INTR_MASK` fields would change interrupt behavior without changing field widths.
- Reset fields include sticky, FLR exception, auto-clear, grace timeout, and dummy response controls. Errors in these masks could affect PCIe reset recovery, SR-IOV state preservation, or host/device response handling.
- Full-width and high-bit masks use `L` suffixes. Consumers should keep them in established unsigned register-helper contexts to avoid signed-width surprises, especially for `0x80000000L` fields.
- The PCI configuration-space portion mixes 8-bit, 16-bit, and 32-bit register fields. Callers must pair these masks with the correct access width and register offset from companion definitions.
- This is generated hardware data. Manual edits are high risk unless backed by the ASIC register database or a documented hardware erratum.

## Unresolved Cross-Chunk References

- Lines before 48791 contain the `BIF_GFX_DRV_VPU_RST` comment and the earlier `DRV_MODE1_*__SHIFT` macros. This chunk begins at only the final visible shift and the masks for that register.
- Earlier chunks also contain `SELF_SOFT_RST` definitions immediately preceding this range; this chunk starts after that register family has ended.
- Line 51197 stops inside `BIF_CFG_DEV0_EPF0_0_PCIE_VC0_RESOURCE_CNTL`. The next chunk is needed for `BIF_CFG_DEV0_EPF0_0_PCIE_VC0_RESOURCE_CNTL__VC_ENABLE_MASK`, VC0 resource status, VC1 resource fields, and later PCIe enhanced capability definitions.
- Address definitions for all visible registers are not present in this slice and must be correlated with matching NBIO 7.2.0 register offset headers during final per-file synthesis.
- Runtime call paths that read or write these fields are outside this chunk; this report identifies the macro surface and implied hardware domains but not every driver use site.
