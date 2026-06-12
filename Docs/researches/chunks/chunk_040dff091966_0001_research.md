# Chunk Research: chunk_040dff091966_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Line range: 1-2948

## Scope

This chunk is the opening part of a generated AMD NBIO 2.3 register-default header. It contains the copyright/license prologue, the `_nbio_2_3_DEFAULT_HEADER` include guard, and 2782 value macros ending partway through the SMN-view EPF0 PCIe configuration block at line 2948. There is no executable C code, no types, and no functions; the API surface is the set of preprocessor symbols that other AMDGPU register programming code can include.

## APIs And Data Surface

- Header guard: `_nbio_2_3_DEFAULT_HEADER` starts in this chunk and is not closed here, so the matching `#endif` is in a later chunk.
- Macro naming families:
  - `mm..._DEFAULT`: MMIO-style NBIO register defaults, mainly lines 25-1720.
  - `cfg..._DEFAULT`: PCI configuration-space defaults, mainly lines 379-1719.
  - `smn..._DEFAULT`: SMN-addressed defaults and aliases, starting at line 1721 and continuing past this chunk boundary.
- Address blocks covered in this chunk include:
  - PF/system decode and scratch/index windows: `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`, `nbio_nbif0_bif_bx_SYSDEC`, `nbio_nbif0_syshub_mmreg_syshubdec`.
  - RCC straps, endpoint, downstream, downstream-port, and port defaults for device 0.
  - BIF/BX control, doorbell, BACO, LUT, pad, mailbox, HDP flush, and GPUIOV defaults.
  - GDC and SYSHUB direct defaults, including clock-gated domains.
  - PCIe config defaults for `PSWUSCFG0_0`, `BIF_CFG_DEV0_EPF0_0`, `EPF1_0`, `EPF2_0`, `EPF3_0`, `SWDS`, and the start of SMN `BIF_CFG_DEV0_EPF0`.
  - Reset and RAS blocks for GDC and BIF.
- Important non-zero identity/configuration defaults visible here:
  - AMD vendor ID `0x00001002` appears for endpoint functions and SWDS config blocks.
  - Function device IDs include EPF0 `0x7310`, EPF1 `0xab38`, EPF2 `0x7316`, and EPF3 `0x7314`.
  - Adapter IDs combine device/vendor values, for example `0x73101002`, `0xab381002`, `0x73161002`, and `0x73141002`.
  - PCI capability list pointers and enhanced capability-list defaults define fixed reset-time PCIe capability topology, including PCIe, MSI, VC, AER, BAR, DPA, secondary PCIe, ACS, ATS, PRI/page request, PASID, MC, LTR, ARI, SR-IOV, TPH, DLF, 16GT PHY, margining, and GPUIOV/vendor-specific blocks.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time flow is include-guard gating: if `_nbio_2_3_DEFAULT_HEADER` is already defined, all macro definitions in this header are skipped. Register grouping is conveyed by `// addressBlock:` comments, not by conditional compilation.

## State Model

The chunk encodes reset/default hardware state as constants:

- Most registers default to `0x00000000`, especially scratch, status, log, mailbox, BAR address, counter, and reserved registers.
- Strap defaults describe platform/device identity and PCIe feature availability. Notable strap values include RCC/BIF strap values (`0x00040a00`, `0x00400108`, `0x000a0079`, `0x31130010`), port straps (`0x54228f20`, `0x10221479`, `0x1c6fe009`, `0x5ffff849`, `0xaf800000`), and endpoint function straps.
- Link/power-management defaults include DPA allocations (`0xfa`, `0xc8`, `0x96`, `0x64`, `0x4b`, `0x32`, `0x19`, `0x0a`), LTR control `0x00007468`, BACO exit timers, and power/clock gate controls.
- PCIe lane training defaults are repeated per lane: `0x00007f7f`, `0x00007f00`, `0x000000ff`, `0x000000f0`, and margining lane control `0x00009c38` depending on block/function.
- Reset/RAS defaults include GDC reset controls (`0x0000003b`, `0x00000009`, `0x00100001`), BIF reset controls (`0xb0000055`, `0x000e0648`, `0x80070000`, `0x00104900`), per-PF FLR reset defaults, D3HOTD0 reset defaults, and RAS leaf controls such as `0x00000f61`.
- There are two parallel views of many defaults: earlier `mm`/`cfg` symbols and later `smn` symbols with equivalent or closely related values. Consumers must choose the symbol namespace matching their access path.

## Dependencies

- This header has no `#include` dependencies and introduces only preprocessor constants.
- Downstream code depends on exact macro names from AMD register-generation tooling. The same source tree likely pairs this file with address and shift/mask headers for NBIO 2.3, but those are outside this chunk.
- Consumers need hardware knowledge for interpreting bit fields; this file only supplies raw 32-bit defaults and address-block labels.
- Generated naming and ordering are important dependencies: broad mechanical changes can break code that expects canonical AMDGPU register header symbols.

## Risks

- The file is generated-style data. Manual edits risk desynchronizing defaults from AMD hardware specifications or from sibling address/mask headers.
- Many defaults are security- and virtualization-sensitive: SR-IOV, ATS, PASID, PRI/page request, GPUIOV, BAR resize, doorbell aperture, mailbox, HDP coherency, and RAS/reset values affect device enumeration, isolation, error handling, and virtualization behavior.
- Duplicate-looking symbols across `mm`, `cfg`, and `smn` namespaces are intentional access-path variants, but they raise a review risk: a consumer using the wrong namespace may compile while programming the wrong register path.
- This chunk ends in the middle of the SMN EPF0 PCIe config block after `smnBIF_CFG_DEV0_EPF0_PCIE_ACS_CNTL_DEFAULT`; later capability defaults for that same block are outside the requested range.
- Some generic-looking `smn` names, such as `smnPCIE_F1_DPA_SUBSTATE_PWR_ALLOC_*_DEFAULT`, `smnRCC_RESET_EN_DEFAULT`, and `smnHARD_RST_CTRL_DEFAULT`, could collide conceptually with similarly named defaults in other NBIO versions if headers are mixed incorrectly.

## Unresolved Cross-Chunk References

- The include guard closes after this chunk; the final `#endif` must be checked in a later chunk.
- The SMN `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` block begins at line 2804 and is incomplete at line 2948. Later chunks should cover the remaining EPF0 SMN PCIe capabilities after ACS, likely continuing with ATS, page request, PASID, MC, LTR, ARI, SR-IOV, TPH, DLF, PHY, margining, resize BAR, and GPUIOV defaults based on the earlier `cfgBIF_CFG_DEV0_EPF0_0` pattern.
- This chunk does not show consumers of these macros, so it cannot confirm which defaults are actively programmed by AMDGPU versus retained as generated reference data.
- Address constants and bitfield masks are not present in this default header chunk; resolving actual register offsets and field meanings requires sibling NBIO 2.3 headers in other files or chunks.
