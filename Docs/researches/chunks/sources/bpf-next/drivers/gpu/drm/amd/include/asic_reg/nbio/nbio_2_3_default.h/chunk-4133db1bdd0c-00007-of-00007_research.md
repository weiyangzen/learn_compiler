## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`

Partial view of a generated AMD GPU NBIO register-default header. This chunk defines reset/default values for NBIO/BIF/PCIe configuration-space and internal MMIO registers, mostly as `#define ..._DEFAULT 0x...` constants. It ends the header with `#endif`.

Important visible groups:

- SR-IOV virtual function PCIe config defaults for `VF28`, `VF29`, and `VF30`, plus the tail of `VF27`.
- Repeated PCIe capability defaults include `CAP_PTR_DEFAULT 0x00000048`, `PCIE_CAP_LIST_DEFAULT 0x0000a000`, `PCIE_CAP_DEFAULT 0x00000002`, `LINK_CAP_DEFAULT 0x00000d04`, `DEVICE_CAP2_DEFAULT 0x00010000`, `LINK_CAP2_DEFAULT 0x0000001e`, `MSI_MSG_CNTL_DEFAULT 0x00000082`, AER capability list `0x20020000`, ATS enhanced capability list `0x2c000000`, and adapter ID `0x73101002`.
- Shadow/config-access registers: `cfgSHADOW_*`, `cfgSUC_*`, `cfgPCIE_INDEX/DATA`, `cfgSYSHUB_INDEX/DATA`, BIOS scratch registers, and GFX MMIO remap/CAM defaults.
- PCIe strap and RCC defaults such as `cfgRCC_BIF_STRAP*`, `cfgRCC_DEV0_PORT_STRAP*`, `cfgRCC_DEV0_EPF0_STRAP*`, and `cfgRCC_DEV0_EPF1_STRAP*`; these contain many nonzero hardware configuration constants.
- Endpoint/downstream PCIe controls: `cfgEP_PCIE_*`, `cfgDN_PCIE_*`, `cfgPCIE_*`, DPA substate power allocation defaults, error control defaults, and link-speed control defaults.
- BIF/BX block defaults: reset control, interrupt control, doorbell controls, BACO timers, address LUT entries `0..15`, HDP flush remap controls, GPUIOV config sizes, pad controls, mailbox buffers, and transition-pending registers.
- GDC/NGDC defaults: `cfgA2S_*`, `cfgNGDC_*`, doorbell range defaults, and power-gating controls.
- MSIX vector table defaults for `cfgRCC_DEV0_EPF0_GFXMSIX_VECT0..3_*`, with vector control defaulting to `0x00000001`.

Dependencies are implicit C preprocessor use only: this chunk declares constants and does not include types, functions, structs, or other headers. Its consumers are expected to include this header alongside matching register offset/field headers and use the constants when programming or validating AMD NBIO 2.3 hardware state.

Integration role: it is ABI/binary-tooling relevant because the values encode hardware-visible PCIe/MMIO reset defaults. Driver initialization, diagnostics, register dumps, or generated register tooling may rely on exact macro names and literal values matching ASIC documentation.

Risks:

- The file appears generated and highly repetitive; manual edits can easily introduce one-off mismatches across VF blocks.
- Many defaults are `0x00000000`, so meaningful nonzero values like strap defaults, adapter IDs, capability pointers, reset bits, BACO timers, LUT mappings, and MSIX mask bits require extra attention.
- Macro names are long and encode block/function/register identity; renaming would break consumers even if values stay unchanged.
- This is a partial chunk, so include guards, comments, generation metadata, and earlier register blocks are not visible.

Study notes: treat this as a register database, not algorithmic code. Compare repeated VF blocks structurally, then focus on nonzero defaults and addressBlock comments to understand which NBIO sub-block each set configures.
