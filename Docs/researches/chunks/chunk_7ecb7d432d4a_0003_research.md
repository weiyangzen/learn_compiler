# Chunk Research: chunk_7ecb7d432d4a_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 4882-7324

## Scope

This chunk is part of the generated AMD NBIO 7.4 register shift/mask header. It contains preprocessor constants only: no C functions, structs, enums, storage, or runtime branches. The visible API is a large set of `#define` names that encode field low-bit positions (`__SHIFT`) and already-shifted masks (`_MASK`) for PCIe/NBIO configuration-space registers.

Within this slice there are 2094 visible `#define` entries: 1042 shift macros and 1052 mask macros. The line range begins in the middle of the `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP2` register group and ends after only the first shift macro for `BIF_CFG_DEV0_SWDS0_LINK_CNTL`, so both chunk boundaries expose incomplete register groups.

## API Surface

The exported API is macro-only. Consumers include this file with the matching address definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`; direct include sites visible elsewhere in the AMD tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_4.c`, SMU power-management files for Arcturus/Aldebaran/SMU 13, and Vega20 powerplay headers.

The naming convention is stable:

- `REGISTER__FIELD__SHIFT` gives the field's low-bit position.
- `REGISTER__FIELD_MASK` gives the already-positioned bit mask.
- Register block comments such as `//BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_STATUS` group the paired shift and mask definitions for one hardware register.

Visible macro families:

- `BIF_CFG_DEV0_EPF1_0_*`: endpoint-function PCIe configuration fields for device/link capabilities, MSI/MSI-X, vendor-specific extended capabilities, virtual channel resources, error reporting, BAR resizing, DPA, ACS/ATS/PASID/ARI/SR-IOV, TPH, 16 GT/s PHY capabilities, lane equalization, lane margining, and GPU IOV vendor-specific registers.
- `BIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`: GPU IOV virtualization control/status fields, including SR-IOV shadow state, interrupt enable/status bits for many engines, reset control, hypervisor/VM mailbox dwords, FB totals/offsets, per-VF FB size/offset pairs, and per-engine scheduler dword payload registers.
- `BIF_CFG_DEV0_SWDS0_*`: the beginning of the downstream-switch/bridge configuration address block, covering vendor/device identity, command/status, bus numbering, I/O/memory aperture windows, interrupt bridge control, power-management capability/status, PCIe capability, device capability/control/status, link capability, and the first `LINK_CNTL` field.

## Register Groups And State

Lines 4882-4969 finish PCIe capability version 2 metadata for `BIF_CFG_DEV0_EPF1_0`: device capability/control/status 2 and link capability/control/status 2. These fields expose completion-timeout policy, ARI/AtomicOp/IDO/LTR/OBFF controls, 10-bit tag controls, target link speed, compliance/deemphasis controls, equalization status, RTM presence, crosslink state, and downstream component presence.

Lines 4970-5040 cover slot-capability placeholders and interrupt capability blocks. Slot capability/control/status 2 are represented as reserved fields, while MSI and MSI-X groups define capability-list pointers, enable bits, message address/data fields, mask/pending registers, MSI-X table and PBA BIR/offset fields.

Lines 5041-5143 cover vendor-specific and virtual-channel extended capability metadata. The fields include extended capability IDs/versions/next pointers, VSEC IDs/revisions/lengths, scratch registers, port VC capability/control/status, and VC0/VC1 resource capability/control/status fields such as TC/VC arbitration tables, reject snoop transactions, load-table controls, VC enable, and negotiation pending state.

Lines 5144-5339 cover PCIe serial-number and advanced-error-reporting state. The uncorrectable error status/mask/severity groups expose error bits for data link protocol, surprise down, poisoned TLP, flow-control protocol, completion timeout, completer abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, atomic egress blocked, TLP prefix blocked, poisoned TLP egress blocked, DMWR, IDE check, and parity conditions. Correctable error status/mask exposes receiver, bad TLP/DLLP, replay rollover, replay timer timeout, advisory non-fatal, corrected internal, header-log overflow, and DMWR egress blocked bits. The AER control group adds ECRC generation/check controls, multiple-header recording, TLP prefix log controls, and completion-timeout prefix/header log capability. Header and TLP prefix log registers are full-width payload fields.

Lines 5340-5485 define PCIe BAR extended capability, power budget, and dynamic power allocation groups. BAR1-BAR6 capability/control macros expose resizable BAR support and selected BAR size. Power-budget macros encode data select/type/scale/base-power fields and system allocation. DPA macros define substate support, transition-latency unit/value, substate status/control, and eight substate power-allocation registers.

Lines 5486-5719 cover secondary PCIe capability, lane equalization, and ACS. Link control 3 and lane error status sit before 16 lane equalization-control groups, each with downstream/upstream port transmit preset fields and preset-hint fields. ACS capability/control fields expose source validation, translation blocking, P2P request/completion redirect, upstream forwarding, egress control, direct translated P2P, enhanced capabilities, and ECI support/enables.

Lines 5720-5950 define ATS, Page Request, PASID, multicast, LTR, ARI, and SR-IOV capability metadata. The groups expose capability-list IDs/versions/pointers, invalidate queue depth, STU controls, Page Request enable/reset/status/capacity/allocation, PASID width and execute/privileged mode support/enables, multicast address/receive/block masks, LTR latency fields, ARI next-function and forwarding controls, and SR-IOV VF counts, page sizes, VF BARs, VF stride/offset, VF device ID, and migration-state array offset.

Lines 5951-6105 cover TPH requester, data-link feature, 16 GT/s PHY, and 16-lane equalization fields. TPH macros expose requester modes, interrupt-vector mode, ST-table size/location/BIR/offset, and ST-table enable. 16 GT/s fields expose link speed support, TX preset control, equalization complete/fail bits, parity mismatch status, and per-lane 16 GT/s downstream/upstream transmit presets.

Lines 6106-6408 define PCIe lane margining capability, port status, and lane 0-15 margining control/status pairs. Lane control groups include receive-number, margin type, usage model, margin payload, go/clear/error-count command bits. Lane status groups expose error count limits, sampling report fields, voltage/timing margin results, and ready/software-ready state. This is all field metadata; the command sequencing and polling behavior are external.

Lines 6409-6475 cover VF resizable BAR extended capability for VF BAR1-BAR6. Each VF BAR has a capability mask and a selected-size control field, parallel to the physical-function BAR groups earlier in the chunk.

Lines 6476-7001 cover GPU IOV vendor-specific metadata for endpoint function 1. The interrupt enable/status groups are dense bitmaps for mailboxes, messages, doorbells, RLCP, IH, SEM, GFX, SDMA, UVD, MMSCH, VCE, XDMA, PF/VF FLR, register-access, VM-busy, ATS invalidation, event notification, live migration, and bad-page events. HVVM mailbox dwords split a 32-bit register into named byte/word-sized mailbox and doorbell fields. The context/FB/offset/P2P groups expose virtualization layout fields, followed by per-VF framebuffer size/offset pairs for VF0 through VF30. The final scheduler payload groups (`UVDSCH`, `VCESCH`, `GFXSCH`, `UVD1SCH`) expose full-width dword payloads.

Lines 7004-7324 start a new address block, `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`, for `BIF_CFG_DEV0_SWDS0_*` bridge/downstream-switch configuration fields. The chunk covers standard PCI/PCIe bridge configuration identity and command/status fields, class/header/BIST, base/limit windows for I/O, memory, and prefetchable memory, secondary-status and bridge-control bits, PM capability/status/data fields, PCIe capability/device capability/control/status, link capability, and then only `BIF_CFG_DEV0_SWDS0_LINK_CNTL__PM_CONTROL__SHIFT` before the line range ends.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated declaration order:

1. Continue the current register group from the previous chunk.
2. Emit all `__SHIFT` macros for a register.
3. Emit all corresponding `_MASK` macros for that register.
4. Move to the next register comment or address-block comment.

Runtime behavior is external. Driver code must combine these field constants with matching register address macros and access helpers to read, mask, shift, preserve, or write hardware registers.

## Dependencies

This chunk depends on file-level context outside the slice for the include guard and license/prologue. It also depends on the matching NBIO 7.4 offset header for actual register addresses; these macros describe fields but do not identify MMIO/SMN/config-space offsets by themselves.

The field semantics depend on AMD NBIO/PCIe hardware definitions. Names encode many PCIe-standard and AMD-specific concepts, but the header does not define value enumerations, legal write sequences, side effects, reset values, timing units, read-only versus write-only behavior, or whether status bits are sticky/write-one-to-clear.

The register families are coupled to generated ASIC-version headers. Similar names exist in other NBIO versions such as `nbio_7_0_sh_mask.h` and `nbio_7_11_0_offset.h`, but consumers must include the version-matched offset and mask headers because bit positions, present registers, and VF counts can differ.

The visible include sites show integration with `amdgpu/nbio_v7_4.c` and power-management code. Those consumers may use only a subset of the macros directly; many macros exist to mirror the hardware register contract even when no current driver path references them by name.

## Risks

- Boundary risk: lines 4882-4892 contain only the mask half of `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP2`; its shift definitions are immediately before this chunk.
- Boundary risk: line 7324 contains only `BIF_CFG_DEV0_SWDS0_LINK_CNTL__PM_CONTROL__SHIFT`; the rest of the `LINK_CNTL` group, including corresponding masks, is in the next chunk.
- Generated-header drift risk: these constants must stay synchronized with the NBIO 7.4 hardware spec and the matching offset header. An incorrect mask or shift compiles cleanly but can read wrong status bits or write incorrect hardware control fields.
- Reserved-bit risk: the chunk exposes many `RESERVED` masks. Runtime code should usually preserve reserved bits rather than writing arbitrary values unless a hardware programming sequence explicitly says otherwise.
- Width risk: masks range from byte/word fields such as `0xFFL` or `0xFFFFL` to full 32-bit fields such as `0xFFFFFFFFL`. Callers that assume a uniform 16-bit PCI config field can mishandle extended-capability or vendor-specific registers.
- Repetition risk: lane 0-15 equalization/margining, BAR1-BAR6, and VF0-VF30 FB groups are mechanically similar but not interchangeable. Downstream copy/paste mistakes can target the wrong lane, BAR, or VF while still compiling.
- Semantic risk: command-like fields such as lane margining `GO`, `CLEAR_ERROR_LOG`, Page Request `RESET`, SR-IOV controls, and GPU IOV reset/interrupt bits likely require ordering and polling rules not expressed in this header.
- Virtualization risk: GPU IOV mailbox, interrupt, VF framebuffer, and P2P-over-XGMI fields affect PF/VF isolation and resource partitioning. Misprogramming these fields can have broader isolation or availability impact than ordinary status reads.

## Unresolved Cross-Chunk References

- Previous chunk: `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP2` begins before line 4882 with its shift definitions and the first masks. This chunk starts with the remaining masks.
- Next chunk: `BIF_CFG_DEV0_SWDS0_LINK_CNTL` continues after line 7324 with the rest of its shift macros and all masks, followed by additional `SWDS0` PCIe link/status and capability fields.
- Whole-file context: the file prologue, include guard, earlier NBIO address blocks, and final epilogue are outside this slice.
- Offset context: the matching register-address macros in `nbio_7_4_offset.h` are outside this chunk, so this report cannot map each field group to its numeric register offset.
- Runtime context: read/write call sites and hardware sequencing rules are outside this header. This chunk alone cannot distinguish read-only status, sticky error status, write-one-to-clear bits, self-clearing control bits, or fields requiring firmware coordination.
