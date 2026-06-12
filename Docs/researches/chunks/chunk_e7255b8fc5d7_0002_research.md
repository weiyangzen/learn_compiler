# Chunk Research: chunk_e7255b8fc5d7_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 2436-4881

## Scope

This chunk is a generated AMD NBIO 7.4 register field header segment. It contains preprocessor constants only: register-field `__SHIFT` values and corresponding `_MASK` values for PCI configuration-space style registers. There are no C functions, structs, enums, data objects, or executable control-flow statements in this range.

Within the requested lines there are about 2,094 `#define` lines, split across about 350 register-comment blocks. The dominant prefix is `BIF_CFG_DEV0_EPF0_0_` through line 4542, then the chunk switches to `BIF_CFG_DEV0_EPF1_0_` after the `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` marker at line 4543.

## API Surface

The exposed API is macro-based. Consumers include this header and combine:

- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>_MASK`

These constants let driver code isolate or construct bitfields in NBIO/PCIe configuration registers. The chunk does not define register addresses; it only defines field positions and masks. Address macros for the same register names are expected from neighboring generated AMD ASIC register headers.

Important register families visible in this chunk:

- EPF0 PCIe capability continuation: `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, slot capability/status, MSI, MSI-X, vendor-specific, virtual-channel, AER, BAR resize, power budget, DPA, secondary PCIe, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, TPH, data-link feature, 16GT PHY, lane equalization, lane margining, VF resize BAR, and GPU IOV vendor-specific registers.
- EPF1 PCI config start: vendor/device ID, command/status, class/header/BIST, BARs, adapter/ROM/capability pointer, interrupt/min-grant/max-latency, vendor capability, PM capability/control, PCIe capability, device/link capability/control/status, and the beginning of `DEVICE_CAP2`.

Representative field semantics include:

- Link management fields such as target/current speed, negotiated width, retrain/link disable, equalization phase success, link bandwidth notifications, and 8GT/16GT status.
- Interrupt and message fields for MSI/MSI-X and GPUIOV interrupts.
- Error-reporting fields for AER uncorrectable/correctable status, masks, severities, ECRC controls, and TLP/header logs.
- Virtualization fields for SR-IOV VF counts, VF BARs, page sizes, VF migration state, GPU IOV VF mailbox acknowledgments/valid bits, per-VF framebuffer allocation, scheduler DWORD windows, and P2P-over-XGMI enablement.
- Address/BAR sizing fields for normal BAR and VF resize BAR capability/control registers.

## Control Flow

There is no runtime control flow in this chunk. Ordering is still semantically important because generated register headers are organized in hardware register order:

1. The chunk begins inside an existing EPF0 `DEVICE_CNTL2` definition block.
2. EPF0 capability blocks proceed through standard PCIe extended capabilities and GPU IOV vendor-specific capability definitions.
3. At line 4543, the generated address-block marker switches the namespace from EPF0 to EPF1.
4. EPF1 starts at basic PCI config header fields and continues into PCIe capability fields.
5. The chunk ends before the EPF1 `DEVICE_CAP2` mask block is complete.

Driver code using these macros supplies all procedural behavior elsewhere: read register, apply mask/shift, alter field, and write back as needed.

## State Encoded

The macros describe hardware and configuration state rather than holding state themselves.

EPF0 state categories:

- PCIe capability/control state: completion timeout, ARI, atomic operations, IDO, LTR, OBFF, end-to-end TLP prefix blocking, supported and target link speeds, 8GT equalization, and slot/MSI/MSI-X fields.
- Virtual channel state: port VC capabilities, arbitration controls, VC resource capabilities, VC controls, and status.
- AER state: uncorrectable/correctable error status bits, corresponding masks, severity bits, ECRC capability/enables, and header/prefix logs.
- Power and performance state: power budget, DPA substates, latency indicators, LTR latency values, data-link feature negotiation, and 16GT equalization/parity status.
- Security/translation/virtualization state: ACS, ATS, PRI/page request, PASID, multicast, ARI, SR-IOV, TPH requester, VF BARs, and migration-state offsets.
- Lane state: per-lane equalization controls for lanes 0-15, 16GT per-lane presets, and per-lane margining command/status fields.
- GPU IOV state: SR-IOV shadow values, interrupt enables/status for GFX/UVD/UVD1/VCE/HVVM mailbox events, soft PF FLR control, mailbox payload/ack/valid bits for PF and VFs, context location/offset/size, total framebuffer accounting, per-VF framebuffer size/offset for VF0-VF30, and raw scheduler DWORD windows for UVD, VCE, GFX, and UVD1.

EPF1 state categories:

- Standard PCI config identity and command/status state: vendor/device IDs, command enables, status/error bits, class/revision/header/BIST, BARs, ROM BAR, capability pointer, interrupts, and legacy latency/grant fields.
- Power management state: PM cap list/capability and PM status/control fields including D-state, PME enable/status, data select/scale, and bus power controls.
- PCIe capability state: device type, slot flag, message number, payload/read-request sizing, error enables, FLR, link speed/width capabilities, ASPM/link controls, link training/status, and the partial `DEVICE_CAP2` feature bitmap.

## Dependencies

This chunk depends on the larger generated AMD register-header ecosystem:

- Register-address definitions for `BIF_CFG_DEV0_EPF0_0_*` and `BIF_CFG_DEV0_EPF1_0_*` are outside this chunk.
- Field access helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or local AMDGPU read/modify/write helpers are outside this header.
- The macro naming convention must remain synchronized with generated register address headers and any C code that token-pastes register and field names.
- Hardware semantics come from NBIO 7.4/PCIe configuration-space definitions. The header alone does not encode access permissions, write-one-to-clear behavior, reset values, or side effects.

## Risks

- Boundary risk: line 2436 starts mid-block in `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL2`. Earlier `CPL_TIMEOUT_VALUE`, `CPL_TIMEOUT_DIS`, and `ARI_FORWARDING_EN` shift definitions and the block label are in the prior chunk.
- Boundary risk: line 4881 ends mid-block in `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP2`. Masks after `CAS128_CMPLT_SUPPORTED_MASK` are in the next chunk.
- Generated-name fragility: callers may token-paste exact `REGISTER__FIELD` macro names. Any rename, typo, or inconsistent field spelling can become a compile failure or, worse, target the wrong bit if a similar macro exists.
- Width mismatch risk: masks use `L`-suffixed integer constants. Most are 16-bit or 32-bit fields, but consumer code must use sufficiently wide unsigned types when shifting or combining fields.
- Read/write semantics are not visible here. Some fields named `STATUS`, `PENDING`, `ERR_STATUS`, `INTR_STATUS`, or `RESET_CONTROL` may have hardware side effects on write, but this chunk only provides masks.
- Repeated per-lane/per-VF/per-DWORD patterns are easy to handle incorrectly by manual copy/paste. Table-driven callers should verify lane/VF bounds against the visible macro coverage: lanes 0-15 and VF framebuffer entries VF0-VF30 in this chunk.

## Unresolved Cross-Chunk References

- The full EPF0 `DEVICE_CNTL2` register definition begins before line 2436. A merged report should combine this chunk with the previous one to capture all shift/mask pairs for that register.
- EPF0 definitions before this chunk likely include the beginning of the PCIe capability set, including `DEVICE_CAP2` and earlier PCI config fields.
- EPF1 `DEVICE_CAP2` continues after line 4881 with remaining masks for `NO_RO_ENABLED_P2P_PASSING`, `LTR_SUPPORTED`, `TPH_CPLR_SUPPORTED`, ten-bit tag support, `OBFF_SUPPORTED`, extended format, end-to-end TLP prefix support, max prefixes, and emergency power reduction fields.
- The following chunk likely continues EPF1 through `DEVICE_CNTL2`, `LINK_CAP2`, extended capabilities, and possibly later endpoint/function blocks.
- All actual register offsets, reset values, and access-policy metadata must be resolved from adjacent generated register-offset headers or earlier/later portions of this source file.
