# Chunk Research: chunk_14a07a114037_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 1-2455

## Scope and Role

This chunk is the opening portion of a generated AMD NBIO 7.7.0 register shift/mask header. It contains no functions or executable control flow; its API surface is preprocessor constants used by AMDGPU NBIO code and register helper macros to compose, extract, and test bitfields in NBIO/PCIe configuration registers.

The visible range covers the license and include guard, a small NB configuration block, the complete `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` root-complex PCI configuration mask block, and the beginning of the matching `dev1` block through part of `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_SEVERITY`. Line 2455 stops before that DEV1 severity register's final mask constants and before the later DEV1 corrected-error, lane/equalization, margining, and subsequent address blocks.

## Visible APIs and Register Constants

- Header guard: `_nbio_7_7_0_SH_MASK_HEADER`.
- Macro naming scheme: each bitfield is exposed as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Callers typically combine these with AMDGPU helpers such as `REG_SET_FIELD()` and `REG_GET_FIELD()`, or with direct mask/shift operations.
- The first address block, `nbio_iohub_nb_nbcfg_nb_cfgdec`, defines masks for `NB_VENDOR_ID`, `NB_DEVICE_ID`, `NB_COMMAND`, `NB_STATUS`, `NB_REVISION_ID`, `NB_CACHE_LINE`, `NB_LATENCY`, `NB_HEADER`, `NB_ADAPTER_ID`, `NB_ADAPTER_ID_W`, and `NBCFG_SCRATCH_4`.
- The main visible address block, `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, defines the DEV0 root-complex PCI configuration-space layout from basic vendor/device/command/status registers through PCIe capabilities and extended capabilities.
- DEV0 standard PCI/bridge fields include command bits, status bits, revision/class code fields, BAR/base-address registers, bus-number/latency fields, I/O and memory base/limit windows, bridge control, interrupt line/pin, ROM base address, and capability-list pointers.
- DEV0 power/MSI/SSID/vendor capability fields include PMI capability/status-control, MSI message control/address/data variants, SSID capability, MSI-map capability, and vendor-specific enhanced capability list/header/data words.
- DEV0 PCIe capability fields include device/link/slot/root capability, control, and status registers; second-generation device/link/slot status/control registers; virtual-channel capability/control/status and VC0/VC1 resource registers.
- DEV0 AER fields include enhanced capability list metadata, uncorrectable error status/mask/severity, corrected error status/mask, advanced error capability/control, four TLP header log words, root error command/status, error source IDs, and four TLP prefix log words.
- DEV0 lane and link feature fields include secondary PCIe enhanced capability metadata, lane error status, per-lane 8GT equalization control for lanes 0-15, ACS capability/control, Data Link Feature capability/status, 16GT PHY enhanced capability metadata, 16GT link status, parity mismatch status registers, and per-lane 16GT equalization control for lanes 0-15.
- DEV0 margining fields include PCIe margining enhanced capability metadata, margining port capability/status, and per-lane margining control/status for lanes 0-15.
- The visible DEV1 block starts at line 1636 and mirrors the early DEV0 root-complex definitions: basic PCI config, bridge windows/control, PMI, PCIe device/link/slot/root capabilities, MSI/SSID/MSI-map/vendor-specific capabilities, VC capability/resources, device serial number, and the start of AER uncorrectable status/mask/severity definitions.

## Control Flow

- There is no runtime control flow in this chunk. The preprocessor makes the constants available to any C translation unit that includes the header.
- Runtime use is indirect: AMDGPU code reads or writes an NBIO/PCIe register, applies a visible `_MASK` and `_SHIFT` pair through field helper macros or direct bit arithmetic, then writes the updated value back.
- The paired offset header `nbio_7_7_0_offset.h` supplies register addresses such as `cfgBIF_CFG_DEV0_RC_PCIE_UNCORR_ERR_STATUS`; this header supplies the bit positions within those registers. Correct operation requires the offset and mask headers to remain synchronized.
- Repeated DEV0 and DEV1 register families imply per-device/port selection by choosing the corresponding register name prefix. The chunk itself has no abstraction for iterating lanes or devices; callers must choose the exact generated macro names.

## State and Data Model

- The only state represented here is hardware register layout encoded as compile-time constants.
- Each logical field is represented by two macros: a bit offset and a mask. Single-bit fields have one-bit masks; multi-bit fields expose contiguous masks that callers must shift before comparing or assigning raw field values.
- Width varies by configuration-space register: 8-bit fields such as class-code bytes, 16-bit PCI command/status/MSI control fields, and 32-bit PCIe capability/AER/log fields are all represented with integer literals ending in `L`.
- DEV0 lane families are highly regular. 8GT equalization registers expose downstream/upstream TX preset and RX preset-hint fields; 16GT equalization registers expose DSP/USP TX presets; margining control/status registers expose receiver number, margin type, usage model, and payload fields.
- AER status, mask, and severity registers intentionally repeat field positions with different semantic suffixes. For example an uncorrectable error bit may appear as `*_STATUS`, `*_MASK`, and `*_SEVERITY` at the same bit position but in different registers.

## Dependencies

- The exact source consumer visible in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes both `nbio/nbio_7_7_0_offset.h` and this mask header.
- AMDGPU register access depends on surrounding driver infrastructure such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, `SOC15_REG_OFFSET`, `REG_SET_FIELD`, and `REG_GET_FIELD`. Those helpers are outside this chunk.
- Register addresses are not defined here. Consumers must include or otherwise know the matching `nbio_7_7_0_offset.h` symbols (`cfg...`/`reg...`) to access the hardware locations described by these masks.
- The field definitions mirror PCI/PCIe architectural concepts: standard config header registers, PCI bridge registers, PCI Power Management capability, MSI capability, PCIe capability, AER extended capability, ACS, Data Link Feature, 16GT PHY, and lane margining.
- Similar generated NBIO headers for other versions (`nbio_7_2_0`, `nbio_7_9_0`, `nbio_7_11_0`) contain comparable field families, so version-specific code must include the header that matches the targeted ASIC generation.

## Risks and Invariants

- Mask/shift pairs are generated hardware contract data. A wrong constant can silently corrupt register programming, misreport PCIe/AER state, or toggle unrelated hardware bits.
- The `_MASK` suffix is part of both the macro convention and some field names. Registers such as `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK` are awkward but intentional: the register is an error-mask register and the field is also a mask bit. Consumers must use exact names.
- Several registers are narrower than 32 bits but represented by C integer literals with an `L` suffix. Callers must preserve the hardware access width required by the offset/register-access layer rather than infer width solely from the literal type.
- Some fields are reserved or full-width placeholders (`*_RESERVED`, `TLP_HDR`, `TLP_PREFIX`, `SERIAL_NUMBER_*`, scratch fields). Treating reserved bits as writable policy fields is unsafe unless later hardware documentation explicitly allows it.
- AER status bits often have write-one-to-clear behavior in PCIe hardware. This header does not encode access semantics; callers must know whether a mask is safe for read, write, clear, or preserve operations.
- Capability-list metadata fields (`CAP_ID`, `CAP_VER`, `NEXT_PTR`) describe linked PCIe capability structures. Incorrect masks or stale offsets can break capability traversal and feature discovery.
- DEV0 and DEV1 blocks are similar but not interchangeable. Copying a DEV0 macro into DEV1 code, or the reverse, would target the wrong generated register namespace.
- The line range ends inside the DEV1 uncorrectable error severity block. Any summary or automated parser that treats this chunk alone as a complete DEV1 AER description will miss masks after `UNSUPP_REQ_ERR_SEVERITY_MASK`.

## Unresolved Cross-Chunk References

- Lines after 2455 complete `BIF_CFG_DEV1_RC_PCIE_UNCORR_ERR_SEVERITY` with remaining masks such as ACS violation, internal error, MC blocked TLP, atomic-op egress blocked, TLP prefix blocked, and poisoned TLP egress blocked.
- Later chunks are required for DEV1 corrected-error status/mask, advanced error capability/control, header/TLP-prefix logs, secondary capability, lane error/equalization, ACS, DLF, 16GT PHY, margining, and additional NBIO address blocks.
- The corresponding offset definitions in `nbio_7_7_0_offset.h` are needed to map each visible register name to a concrete config-space offset or SOC15 register offset.
- Access semantics, reset values, side effects, and write-clear behavior are not represented in this mask header and must be recovered from hardware documentation or from driver code that uses these fields.
- The generation source for this header is not visible in this chunk. If these constants need to be changed, the proper workflow may be regenerating the ASIC register headers rather than hand-editing individual macros.
