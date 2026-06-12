# Chunk Research: chunk_db1b4a7e9d9f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 1-2945

## Scope

This chunk is the opening slice of the generated NBIO 6.1 register-default header. It contains the AMD MIT-style license, opens the `_nbio_6_1_DEFAULT_HEADER` include guard, and defines default reset/programming values for PCI configuration-space and MMIO/SMN NBIO registers.

The range is data-only C preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. The visible address blocks cover `cfg` PCIe configuration defaults for PSW upstream/root-style config, device 0 endpoint functions, SWDS bridge config, VF0-VF15 config, then `mm` and `smn` defaults for BIF/SYSHUB/RCC/GDC/SION/reset/RAS/register-shadow blocks. The chunk ends inside `nbio_nbif_rcc_dwn_dev0_RCCPORTDEC`: `smnRCC_DWN_DEV0_1_DN_PCIE_BUS_CNTL_DEFAULT` is included at line 2945, while the following `smnRCC_DWN_DEV0_1_DN_PCIE_CFG_CNTL_DEFAULT` is outside this requested range.

## APIs And Data Defined

- The public surface is a large set of `#define <register>_DEFAULT <hex-value>` constants. The macros are intended as generated register reset/default values, not register offsets or bit masks.
- Lines 1-2945 contain 2,780 `#define` directives, including the include guard. No duplicate macro names appear inside this range.
- Prefix families are significant: early `cfg...` macros describe PCI configuration-space defaults, `mm...` macros describe MMIO/default aliases, and `smn...` macros describe SMN-addressed defaults.
- Most defaults are `0x00000000`, but non-zero defaults encode reset state for PCIe capabilities, interrupt line defaults, link capability/status, error masks/severity, lane equalization, reset controls, clock/QoS controls, doorbell apertures, BACO timers, VDDGFX ranges, HDP remap flush registers, DPA power allocation, MSI-X vector controls, and strap values.

Major visible groups include:

- `cfgPSWUSCFG0_*` for the PSW upstream/root-style PCIe configuration block. It defines standard PCI header fields, bridge ranges, PCIe capability chains, VC, serial number, AER, secondary PCIe, ACS, MC, LTR, ARI, L1 PM, and ESM defaults.
- `cfgBIF_CFG_DEV0_EPF0_0_*` and `cfgBIF_CFG_DEV0_EPF1_0_*` for physical endpoint functions. These include BARs, MSI/MSI-X, PCIe vendor-specific and VC capabilities, AER, BAR enhanced capability, power budget, DPA, secondary PCIe, ACS, ATS, page request, PASID, TPH, MC, LTR, ARI, single-root I/O virtualization, TPH steering tables, and resizable BAR defaults.
- `cfgBIF_CFG_DEV0_SWDS0_*` and later `smnBIF_CFG_DEV0_SWDS1_*` for switch/downstream bridge-like configuration defaults. These have bridge header fields, bridge interrupt pin defaults, PCIe capability defaults, VC/AER/secondary/ACS blocks, and lane equalization defaults.
- `cfgBIF_CFG_DEV0_EPF0_VF0_0_*` through `cfgBIF_CFG_DEV0_EPF0_VF15_0_*` for 16 virtual functions. Each VF block follows the same 79-macro template: PCI header fields, BARs, MSI/MSI-X, vendor-specific capability, AER, TLP prefix logs, ATS, and ARI defaults.
- `mm...` blocks for indexed MMIO windows, SYSHUB index/data, RCC endpoint/downstream/downstream-port defaults, PF RCC defaults, BIF PF defaults, GDC defaults, and MSI-X vector table defaults.
- `smnSYSHUB_MMREG_DIRECT_*` for direct SYSHUB clock-domain, QoS, cache-line, clock-gating, scratch, and NIC400 function-mode defaults.
- `smnSION_*` for repeated SION client credit/burst/timeslot defaults across CL0-CL5, all zero in this chunk.
- `smnSHUB_*` reset defaults and `smnGDC_RAS_LEAF*_CTRL_DEFAULT` RAS leaf controls.
- `smnRCC_*`, `smnBIF_BX_PF1_*`, and `smnRCC_EP_DEV0_1_*` blocks mirroring many of the earlier `mm` defaults with PF1 or SMN-specific naming.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants that consumers use when initializing, restoring, comparing, or documenting NBIO register state.

The typical consuming flow is:

1. NBIO 6.1 or ASIC-specific AMDGPU code includes `nbio_6_1_default.h` alongside matching NBIO offset and shift/mask headers.
2. Code or generated tables refer to a `*_DEFAULT` macro for a register's expected reset/default value.
3. Driver initialization, reset, power-management, virtualization, error-handling, or diagnostic paths use the offset/mask headers to address fields and these default macros as known baseline values.

This chunk therefore affects execution indirectly. A wrong default can cause later code to program an unsafe initial value, mis-detect a register as changed from reset state, mask or classify PCIe errors incorrectly, or restore NBIO state with the wrong bridge/function/PF/VF defaults.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants model NBIO hardware reset/default state for PCIe config, BIF, RCC, SYSHUB, GDC, SION, reset, doorbell, mailbox, BACO, HDP flush, GPUIOV, MSI/MSI-X, RAS, and shadow-register blocks.
- Important non-zero state encoded here includes PCIe capability list links such as `0x0000a000`, PCIe capability IDs such as `0x00000002` and bridge-style `0x00000062`, link capability/status defaults, AER mask/severity values, lane equalization values, SR-IOV system page size, DPA power-allocation tables, strap defaults `0x30000000`, reset-enable defaults, VDDGFX address windows, global doorbell apertures, and SYSHUB QoS/cache-line defaults.
- Endpoint, VF, and bridge templates are highly regular but not identical. For example PF endpoint blocks carry SR-IOV/PASID/TPH/resizable-BAR defaults that VF blocks do not, while SWDS bridge blocks use bridge-oriented header/range fields and bridge link/status defaults.
- The split between `cfg`, `mm`, and `smn` macro names is part of the API because consumers and generated code commonly infer address space or register-family context from the prefix.

## Dependencies

- Direct include users visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`.
- Matching generated headers in the same directory are `nbio_6_1_offset.h`, `nbio_6_1_sh_mask.h`, and `nbio_6_1_smn.h`. This default header supplies values only; offsets, addresses, masks, and shifts are external.
- Runtime register access depends on AMDGPU MMIO/SMN helpers and NBIO-specific code outside this chunk. This header does not show which defaults are actively written versus used only for comparison or documentation.
- Neighbor ASIC default headers such as `nbio_2_3_default.h` and `nbio_7_0_default.h` contain related generated contracts but must not be assumed equivalent to NBIO 6.1.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. These values are hardware contracts; manual edits can silently break PCIe config, error reporting, virtualization, reset, power, or doorbell behavior.
- Macro names are API. Token-pasting or table-generation consumers can break at compile time if a name, prefix, PF/VF number, or suffix changes even when the numeric value is unchanged.
- The repeated PF/VF/SWDS templates make copy-paste mistakes easy to miss. A value that is correct for `EPF0`, `EPF1`, `VF0-VF15`, `SWDS0`, or `SWDS1` may be wrong in another otherwise similar block.
- Many zero defaults are meaningful. Treating zero-valued macros as absent or uninitialized would lose valid reset-state information.
- Non-zero capability-chain values encode ordering/next-pointer information. Changing a single enhanced capability list default can make the generated PCIe capability topology inconsistent with offsets and masks in the companion headers.
- Chunk-local analysis must account for the open include guard and the cut inside an address block. This range is not a syntactically complete standalone header.
- The address block comments are generated metadata and useful for grouping; downstream research should preserve them when comparing this chunk with offset/sh-mask/smn headers.

## Unresolved Cross-Chunk References

- The rest of `nbio_6_1_default.h` after line 2945 contains the remainder of `nbio_nbif_rcc_dwn_dev0_RCCPORTDEC`, additional SMN/RCC/BIF/NBIO blocks, and the closing `#endif`.
- Field-level meaning for each non-zero default requires `nbio_6_1_sh_mask.h`; this chunk only exposes whole-register default values.
- Address resolution requires `nbio_6_1_offset.h` and `nbio_6_1_smn.h`; this chunk does not contain register addresses.
- Actual consumers that decide when defaults are written, checked, or ignored are outside this chunk, mainly NBIO 6.1 AMDGPU and Vega10 power-management code.
- The generator/source database for these defaults is not visible here, so the authoritative reason for block ordering, omitted capability sections in VF/SWDS blocks, and prefix transitions from `cfg` to `mm` to `smn` remains external.
