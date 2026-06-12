# Chunk Research: chunk_df3dcac2a5ae_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 1-2469

## Scope and Role

This chunk begins the generated NBIO 7.11.0 register shift/mask header for AMDGPU. It contains the copyright/license prologue, the include guard `_nbio_7_11_0_SH_MASK_HEADER`, and preprocessor constants for register fields in three address blocks:

- `nbio_iohub_nb_nbcfg_nb_cfgdec`, covering NB PCI configuration decode fields from `NB_VENDOR_ID` through `NB_DEVICE_ID_W`.
- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, covering the full visible root-complex PCI/PCIe configuration space for device 0 from basic PCI header fields through PCIe RTR timing data.
- `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`, beginning the parallel device 1 root-complex configuration mask set and continuing through `BIF_CFG_DEV1_RC_PCIE_VC0_RESOURCE_CNTL` at the chunk boundary.

The file is declarative. It defines no C functions, structs, enums, variables, inline helpers, or executable control flow. Its API surface is the set of `#define` names that pair each hardware bitfield with a `__SHIFT` value and a `MASK` value.

## Visible APIs and Entry Points

- The public API is macro-only. Every register field follows the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, using hexadecimal integer constants suffixed with `L`.
- The NB config decode block exposes PCI identity and bridge-control masks, including `NB_VENDOR_ID`, `NB_DEVICE_ID`, `NB_COMMAND`, `NB_STATUS`, class/header/cache/latency fields, subsystem IDs, capability pointer, `NB_PCI_CTRL`, scratch registers `NBCFG_SCRATCH_0` through `_4`, `NB_PCI_ARB`, DRAM base, and `NB_INDEX_DATA_MUTEX0/1`.
- The device 0 root-complex block exposes conventional PCI type-1 configuration fields: vendor/device IDs, command/status, revision/class codes, BARs, bus-number/latency routing, I/O and memory windows, ROM base, interrupt line/pin, bridge control, power-management capability, PCIe capability, slot/root controls, and MSI/SSID/MSI-map capabilities.
- Device 0 also exposes extended PCIe capabilities: vendor-specific capability, virtual channel capability and VC0/VC1 resource registers, device serial number, advanced error reporting, TLP header/prefix logs, secondary PCIe capability, lane equalization registers for lanes 0-15, ACS, data link feature, 16 GT/s PHY/link/equalization status, margining controls/status for lanes 0-15, and RTR timing registers.
- The device 1 block starts the same generated layout as device 0. In this chunk it reaches through the first virtual-channel resource control register; later device 1 VC resource status, VC1, AER, equalization, margining, and RTR definitions are outside the line range.
- These macros are intended to be consumed with AMDGPU register helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_*`, and `WREG32_*`, which rely on exact register-name and field-name spelling.

## State and Data Model

- There is no runtime state in this chunk. The constants model hardware register layout: bit offsets are represented by `__SHIFT`, and bit masks represent field width and location.
- Register width varies by the hardware-defined field: many PCI config fields are 8-bit or 16-bit masks (`0xFFL`, `0xFFFFL`), while full dword data and log registers use `0xFFFFFFFFL`.
- Naming encodes hierarchy and instance identity. `BIF_CFG_DEV0_RC_*` and `BIF_CFG_DEV1_RC_*` are separate macro namespaces for two root-complex device/function configuration regions.
- The dev0/dev1 repeated lane definitions encode per-lane state as independent registers rather than arrays. Examples include 8 GT/s lane equalization, 16 GT/s lane equalization, and PCIe margining lane control/status for lanes 0-15.
- Capability-list macros expose PCI/PCIe linked-list metadata fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR`; the actual register offsets live in the sibling `nbio_7_11_0_offset.h` header.

## Control Flow

- No control flow is implemented here. Inclusion of the header simply makes the preprocessor constants available to compilation units.
- The implicit usage pattern in consuming code is read/modify/write: read a register using an offset macro from `nbio_7_11_0_offset.h`, extract or modify a field using the matching shift/mask macro from this header, then write the register back when needed.
- Capability traversal and PCIe state interpretation happen in consumers, not in this header. This chunk only gives the bit positions needed for those operations.

## Dependencies

- This header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`, which provides register addresses and base-index macros such as `regNB_NBCFG0_NB_PCI_CTRL`, `regNB_NBCFG0_NB_PCI_ARB`, and `regNB_NBCFG0_NB_INDEX_DATA_MUTEX0/1`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` directly includes both `nbio_7_11_0_offset.h` and this mask header. That file uses the broader NBIO 7.11 register definition set with SOC15 and PCIE-port access helpers.
- The macros depend on the AMDGPU register helper convention that a register token and field token can be recombined into generated mask/shift names. A spelling change in either this header or consuming code breaks macro expansion at compile time.
- The layout mirrors PCI/PCIe architectural register definitions, but the generated names are AMD-specific and tied to NBIO 7.11.0 hardware.

## Risks and Invariants

- The constants must match silicon documentation exactly. A wrong shift or mask can silently program the wrong bit, misreport PCIe link state, corrupt MSI/MSI-map setup, alter bridge routing, or break error handling.
- Some masks share overlapping-looking address semantics in PCI configuration space, especially MSI 32-bit versus 64-bit message data/address fields. Correct interpretation depends on the capability mode selected by hardware and software.
- Many fields are status or write-one-to-clear in PCIe/AER contexts. This header does not encode access semantics, so consumers must know whether a field is read-only, sticky, W1C, or read/write.
- The dev0 and dev1 blocks are largely duplicated. Manual edits are risky because a dev0/dev1 mismatch may compile cleanly while targeting only one function incorrectly.
- The line range ends inside the dev1 block, so any analysis of `BIF_CFG_DEV1_RC_*` is incomplete unless later chunks are consulted.
- Full-dword masks use signed-looking `L` suffixed constants such as `0xFFFFFFFFL`. In kernel C this is common for generated headers, but consumers should avoid assumptions about signedness and should use unsigned register variables.
- Reserved fields are given explicit masks in some PCIe capability registers. Using those masks for writes can violate reserved-bit preservation unless consumers perform read/modify/write carefully.

## Unresolved Cross-Chunk References

- The include guard is opened in this chunk but its closing `#endif` is far beyond line 2469.
- Device 1 root-complex definitions continue after the chunk boundary. The next visible register after this chunk is `BIF_CFG_DEV1_RC_PCIE_VC0_RESOURCE_STATUS`, followed by further VC, AER, lane equalization, ACS/DLF/16GT/margining/RTR definitions analogous to device 0.
- Later address blocks in the same generated header are not visible here, so this chunk does not cover all NBIO 7.11 mask macros used by `nbio_v7_11.c`.
- Register address macros are external to this file in `nbio_7_11_0_offset.h`; this chunk cannot by itself map a field mask to an MMIO/config-space offset.
- Access policy, locking, reset sequencing, and register side effects are all implemented by consuming AMDGPU code and hardware documentation, not by this macro header.
