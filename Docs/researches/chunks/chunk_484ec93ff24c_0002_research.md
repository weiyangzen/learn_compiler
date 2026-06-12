# Chunk Research: chunk_484ec93ff24c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Line range: 2949-5830

## Scope

This chunk is a generated-style register-default header segment for AMD NBIO 2.3 PCIe/BIF configuration space. It contains preprocessor constants only: 2,801 `#define` macros in this line range, each naming a register default value with the `smnBIF_CFG_DEV0_*_DEFAULT` convention. There are no C functions, structs, enums, runtime branches, loops, or data objects with storage.

The chunk begins inside the already-open `DEV0_EPF0` address block, covers complete address blocks for `DEV0_EPF1`, `DEV0_EPF2`, and `DEV0_EPF3`, then covers `DEV0_EPF0` virtual-function blocks from `VF0` through the beginning of `VF23`.

## APIs And Exported Surface

The only API surface visible here is the macro namespace exported by including this header:

- `smnBIF_CFG_DEV0_EPF0_*_DEFAULT`: tail of the EPF0 physical-function defaults, starting at ATS/page-request/PASID and continuing through SR-IOV, 16 GT/s PHY, lane margining, VF resizable BAR, and GPU IOV vendor-specific defaults.
- `smnBIF_CFG_DEV0_EPF1_*_DEFAULT`: full EPF1 defaults. This block identifies AMD vendor ID `0x1002`, device ID `0xab38`, header type `0x80`, capability pointer `0x48`, interrupt pin `0x02`, PCIe capability defaults, SR-IOV-related defaults, 16 GT/s PHY/lane defaults, margining defaults, and GPU IOV vendor-specific mailbox/scheduling/VF framebuffer defaults.
- `smnBIF_CFG_DEV0_EPF2_*_DEFAULT`: full EPF2 defaults. This block uses AMD vendor ID `0x1002`, device ID `0x7316`, PCI class fields `BASE_CLASS=0x0c`, `SUB_CLASS=0x03`, `PROG_INTERFACE=0x30`, interrupt pin `0x03`, MSI message control `0x86`, PCIe/AER/BAR/power/DPA/PASID/ARI/TPH defaults, and a 64-entry `PCIE_TPH_ST_TABLE_*` default table.
- `smnBIF_CFG_DEV0_EPF3_*_DEFAULT`: full EPF3 defaults. This block uses AMD vendor ID `0x1002`, device ID `0x7314`, PCI class fields `BASE_CLASS=0x0c`, `SUB_CLASS=0x80`, interrupt pin `0x04`, MSI message control `0x82`, similar PCIe/AER/BAR/power/DPA/PASID/ARI/TPH defaults, and a 64-entry `PCIE_TPH_ST_TABLE_*` default table.
- `smnBIF_CFG_DEV0_EPF0_VF<N>_*_DEFAULT`: repeated virtual-function defaults for EPF0 `VF0` through `VF22` complete in this chunk, plus partial `VF23`. These blocks expose config-space defaults such as vendor/device IDs, command/status, BARs, adapter ID, capability pointer, PCIe capability, link/device capability, MSI/MSI-X, vendor-specific capability, AER logs, ATS, and ARI.

All names are compile-time constants intended for other generated register headers, driver tables, register initialization code, debug tooling, or validation code that needs ASIC reset/default values by symbolic name.

## Address Block Map

- Lines 2949-3155: continuation of `DEV0_EPF0` from a previous chunk. Covers ATS, page request interface, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, 16 GT/s PHY/lane equalization, margining, VF resizable BAR, and GPU IOV vendor-specific defaults.
- Lines 3156-3507: `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, 349 macros.
- Lines 3508-3701: `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, 191 macros.
- Lines 3702-3895: `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, 191 macros.
- Lines 3896-5781: `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp` through `vf22_bifcfgdecp`, 79 macros per complete VF block.
- Lines 5782-5830: beginning of `nbio_nbif0_bif_cfg_dev0_epf0_vf23_bifcfgdecp`, 48 macros visible before the chunk ends.

## Control Flow And Layout

There is no executable control flow. The meaningful ordering is declarative and mirrors hardware config-space layout:

- Each `// addressBlock:` marker starts a register-default namespace for one endpoint function or virtual function.
- Inside each block, defaults are ordered like PCI configuration space: vendor/device identity, command/status/class/header fields, BARs, capability pointer, interrupt fields, standard capability blocks, PCIe enhanced capabilities, and optional vendor-specific or feature-specific register sets.
- Capability-list defaults encode linked-list positions or capability metadata as literal bit patterns, for example `PCIE_CAP_LIST_DEFAULT`, `MSI_CAP_LIST_DEFAULT`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST_DEFAULT`, `PCIE_BAR_ENH_CAP_LIST_DEFAULT`, `PCIE_PASID_ENH_CAP_LIST_DEFAULT`, and `PCIE_TPH_REQR_ENH_CAP_LIST_DEFAULT`.
- The VF blocks are a fixed repeated template. `VF0` through `VF22` are complete in this chunk and have the same default shape: mostly zeroed identity/control registers, `ADAPTER_ID_DEFAULT=0x73101002`, `CAP_PTR_DEFAULT=0x48`, PCIe cap defaults, link capability defaults, MSI defaults, vendor-specific/AER defaults, ATS defaults, and ARI defaults.

## State And Data Semantics

The state represented here is hardware reset/configuration state, not runtime software state.

- Most control/status defaults are zero, which means this header generally describes disabled or reset state until firmware/driver code programs registers.
- EPF1 has a large GPU IOV vendor-specific area. The visible defaults include interrupt enable/status, reset control, HVVM mailbox dwords, context/total framebuffer/offset/region fields, XGMI peer-to-peer enable, per-VF framebuffer fields for VF0-VF30, and scheduling dwords for UVD, VCE, GFX, and UVD1. The defaults are almost entirely zero except `GPUIOV_OFFSETS_DEFAULT=0x0012000c`.
- EPF0 and EPF1 physical-function blocks include 16 GT/s lane equalization defaults for lanes 0-15, with `*_LANE_<N>_EQUALIZATION_CNTL_16GT_DEFAULT=0x000000f0`, and lane margining control defaults of `0x00009c38`.
- EPF2 and EPF3 include 64-entry TPH steering table defaults, all zero.
- Complete EPF0 VF blocks in this chunk use zero vendor/device IDs while retaining adapter ID `0x73101002`; this suggests these are template/shadow defaults rather than enumerated live PCI functions until SR-IOV/VF setup code enables and populates them.
- AER masks/severity differ between physical endpoint blocks and VF blocks: EPF1/EPF2/EPF3 use uncorrectable mask `0x00400000`, severity `0x00440010`, and correctable mask `0x00006000`, while the visible VF blocks default these AER mask/severity fields to zero.

## Dependencies And Consumers

This chunk has no local `#include` directives and no direct calls. Its dependencies are naming and value contracts shared with the rest of the AMDGPU NBIO register header set:

- Consumers must include this header through the appropriate ASIC register include path and reference exact macro names.
- The companion non-default register-address and bitfield headers for NBIO 2.3 are needed to map these defaults to addresses and field meanings. This file only gives default values.
- The values depend on PCI/PCIe config-space semantics: capability pointers, AER, MSI/MSI-X, BARs, ATS, PASID, ARI, SR-IOV, TPH, LTR, DPA, DLF, 16 GT/s PHY, and margining registers.
- Generated driver code or tables that pair `*_DEFAULT` values with register offsets must preserve the EPF/VF namespace and ordering; the macros themselves do not enforce address correctness.

## Risks

- Because this is a generated macro header, copy/paste or generator drift can silently change hardware defaults without compiler type checking. A wrong hex literal still compiles.
- The repeated VF blocks are large and visually similar. A single out-of-pattern VF default can be missed during review unless checked mechanically.
- Partial chunk boundaries hide context: EPF0 starts before this range, and VF23 continues after this range. Any whole-block summary must merge adjacent chunks before drawing complete conclusions.
- Capability-list and enhanced-capability constants are opaque packed values in this header. Reviewers need companion register specifications or bitfield headers to verify that values such as `0x41010025`, `0x44010026`, `0x4c010027`, or `0x20020000` point to the intended capability chain entries.
- Consumers may treat zero defaults as disabled features, but some zero-valued capability/control fields may be placeholders that firmware or hardware later synthesizes. This chunk alone cannot distinguish reset value, generated placeholder, and runtime-populated shadow state.
- EPF2/EPF3 class and MSI differences are visible but not explained locally. Incorrect assumptions about their device roles could lead to applying EPF1/EPF0-style programming to non-equivalent functions.

## Unresolved Cross-Chunk References

- The `DEV0_EPF0` block is already in progress at line 2949; its vendor/device/class/BAR/base PCIe capability defaults are in the preceding chunk.
- `DEV0_EPF0_VF23` begins at line 5782 but is incomplete at line 5830. Its remaining MSI pending/MSI-X/vendor-specific/AER/ATS/ARI defaults are expected in the next chunk.
- The total EPF0 VF count is not fully visible. This chunk reaches VF23, while the preceding EPF0 GPU IOV physical-function defaults mention per-VF framebuffer fields through VF30. Later chunks may define VF24 and beyond.
- The include guard, license/header comments, and any surrounding generated-file metadata are outside this slice.
- Address offsets and bitfield masks are not in this chunk; they must be resolved from companion `nbio_2_3_*` register headers or earlier/later parts of this file set.
