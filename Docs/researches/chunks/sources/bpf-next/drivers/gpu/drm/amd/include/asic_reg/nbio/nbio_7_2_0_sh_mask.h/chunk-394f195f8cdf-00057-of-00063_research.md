## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for NBIO 7.2.0. It defines `#define` constants for register field shifts and masks, mostly under PCIe/BIF configuration spaces for GPU IOV and endpoint functions `EPF2_1` and `EPF3_1`. There is no executable logic here; the file supplies ABI-like hardware register layout constants consumed by driver code that reads, writes, masks, or composes MMIO/config-space register values.

Important symbol patterns:

- `...__SHIFT` gives the starting bit position of a register field.
- `..._MASK` gives the bit mask for that field.
- Register groups are marked by comments like `//BIF_CFG_DEV0_EPF2_1_COMMAND`.
- Address block boundaries are marked by comments such as `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`.
- Literal suffixes use `L`, so callers should be aware of C integer width/sign behavior when combining with wider types.

The visible GPU IOV section defines fields for vendor-specific PCIe GPU virtualization state: SR-IOV shadow enable/count, interrupt enable/status for GFX/UVD/UVD1/VCE and HVVM mailbox events, PF reset control, mailbox payload/ack/valid bits, VF/PF mailbox status bits, framebuffer allocation per VF `VF0_FB` through `VF30_FB`, P2P-over-XGMI enablement, context/region metadata, and scheduler data windows for UVD/VCE/GFX/UVD1. These constants are likely used by virtualization and SR-IOV paths to partition frame buffer space, route mailbox messages, and handle engine completion or hang notifications.

The `EPF2_1` and `EPF3_1` blocks mirror large portions of PCI/PCIe configuration space: vendor/device IDs, command/status, revision/class/header/BIST, BARs, subsystem IDs, capability pointers, PM capability and status/control, PCIe capability, device/link capability/control/status, MSI/MSI-X, vendor-specific extended capabilities, AER uncorrectable/correctable error status/mask/severity, header/TLP-prefix logs, BAR enhanced capability, power budget, DPA, ACS, PASID, ARI, and TPH requester state tables. `EPF2_1` includes a full visible TPH ST table range `0..63`; `EPF3_1` begins the same repeated structure but the chunk ends mid-define in the AER mask area.

Dependencies are implicit: this header depends on C preprocessor inclusion by AMDGPU DRM/NBIO code and on companion address/register-index headers that provide actual register offsets. The visible content only provides field layouts, not register addresses or helper macros.

Integration role: this is a low-level contract between driver source and hardware register definitions. Driver code can combine these masks/shifts with register read/write helpers to isolate fields, set control bits, clear status bits, program PCIe capabilities, manage virtual functions, and inspect error-reporting state.

Risks and maintenance notes:

- The file is likely generated from hardware register databases; manual edits risk silent hardware misprogramming.
- Many repeated `EPF2_1`/`EPF3_1` definitions are structurally identical, so copy/paste or generation errors could be hard to spot by review alone.
- Full-width masks like `0xFFFFFFFFL` and high-bit masks like `0x80000000L` should be used with appropriately unsigned types to avoid sign-extension surprises.
- Status, mask, and severity registers use similar names with different semantics; callers must not confuse enable/mask/status fields.
- The chunk is partial: it starts in the middle of a prior GPU IOV header definition and ends at a truncated `#define`, so include guards, surrounding includes, register offsets, and later `EPF3_1` definitions are not visible.

Study notes: read this header as a hardware map, not as normal application code. The most useful way to navigate it is by register prefix: `BIF_CFG_DEV0_EPF*_1_*` for PCIe endpoint-function config fields, and `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` for GPU virtualization/vendor-specific controls. For each field, pair `MASK` with `SHIFT`: extract with `(value & MASK) >> SHIFT`, and insert by shifting into position before masking.
