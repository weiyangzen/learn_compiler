# Chunk Research: chunk_54a4c1ed01af_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 7406-9850

## Scope

This chunk is a middle slice of the generated NBIO 2.3 shift/mask header for AMD GPU PCIe/NBIO configuration registers. It contains only C preprocessor constants: no functions, structs, enums, executable statements, or include directives appear in this range.

The chunk begins inside the `BIF_CFG_DEV0_EPF1_0_LINK_CAP` mask group, continues through most of the `BIF_CFG_DEV0_EPF1_0` PCIe capability, extended-capability, SR-IOV, ATS/PASID/PRI, lane training, margining, AER, and GPU IOV vendor-specific field definitions, and then switches at line 9601 to the next address block, `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`. It ends inside the `BIF_CFG_DEV0_EPF2_0_DEVICE_CNTL` mask group after `EXTENDED_TAG_EN_MASK`, so the remainder of that register and later EPF2 registers are outside this chunk.

The visible range contains 2,092 `#define` lines: 1,047 `__SHIFT` constants and 1,045 `_MASK` constants. Most definitions, 1,881 of them, belong to `BIF_CFG_DEV0_EPF1_0`; the remaining 211 visible definitions belong to `BIF_CFG_DEV0_EPF2_0`.

## APIs And Data Defined

The public API surface is a generated macro namespace for register bitfield extraction and update. Each field is usually represented by a pair:

- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>__SHIFT`, the bit position.
- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>_MASK`, the bit mask already shifted into register position.

Major visible EPF1 register families include:

- PCIe link and device capabilities: `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, plus 16 GT/s capability/control/status and per-lane equalization fields.
- MSI/MSI-X capability structures: capability list headers, message control, message address/data, masks, pending bits, MSI-X table, and PBA fields.
- PCIe extended capability headers and feature blocks: vendor-specific, VC, port VC, VC0/VC1 resources, device serial number, AER, resizable BAR, power budget, dynamic power allocation, secondary PCIe, ACS, ATS, page request interface, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, PHY 16 GT/s, and margining.
- AER fields: uncorrectable error status/mask/severity bits for DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast-blocked TLP, AtomicOp egress blocking, and TLP prefix blocking; correctable error status/mask bits; advanced error capability/control bits including ECRC generation/check and header-log controls.
- Per-lane training and diagnostics: PCIe lane 0-15 equalization control fields, 16 GT/s per-lane equalization fields, lane error status, margining port capability/status, and lane 0-15 margining control/status fields.
- Address translation and virtualization fields: ACS controls, ATS controls, PRI/page-request controls and status, PASID capabilities/controls, multicast controls, ARI controls, and SR-IOV capability/control/status/VF-count/VF-BAR fields.
- GPU IOV vendor-specific fields: GPUIOV enhanced capability and header fields, SR-IOV shadow, interrupt enable/status bits for GFX/UVD/UVD1/VCE/HVVM mailbox events, soft PF FLR, HVVM mailbox DW0-DW2, context and framebuffer accounting, scheduler offsets, regions, P2P-over-XGMI enablement, VF0-VF30 framebuffer slices, and UVDSCH/VCESCH/GFXSCH/UVD1SCH DWORD payload registers.

The EPF2 portion starts a new PCI configuration function block and defines fields for standard PCI header and early PCIe capability registers: vendor/device ID, command/status, revision and class-code bytes, cache-line and latency registers, header/BIST, BAR1-BAR6, CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant/max latency, vendor and PMI capability headers, power-management capabilities/status/control, SBRN, FLADJ, DBESL/DBESLD, PCIe capability header, PCIe device capability, and the start of PCIe device control.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly through call sites that include this header and use token-pasted register/field names in MMIO configuration helpers.

The typical consuming flow is:

1. An NBIO or GPU virtualization source file includes `nbio_2_3_sh_mask.h` together with a matching offset header such as `nbio_2_3_offset.h`.
2. Code names a register and field through generated macros or helper wrappers.
3. A read/modify/write helper uses the field mask to clear the target bits and uses the shift constant to place the new field value.
4. The resulting register value is written through PCI config-space or MMIO accessors for NBIO/PCIe state.

Because the file is data-only, all branch behavior, polling, retries, interrupt handling, and error recovery live in consuming code. Within this chunk, the only "ordering" signal is the generated register layout: related field pairs are grouped under `//<REGISTER>` comments and consumers rely on exact macro names rather than textual order.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state that consumers may inspect or mutate.

Visible state categories include:

- PCIe link state and policy: link disable, retrain, common clock, ASPM/L1 substate policy, target link speed, hardware autonomous width/speed disable, link bandwidth interrupt enable/status, equalization request/completion/phase status, and 16 GT/s controls.
- PCIe device state: completion timeout programming, relaxed ordering, no-snoop, extended tags, payload and read-request sizes, FLR initiation, power management, and error-reporting enables.
- Interrupt routing and delivery: MSI/MSI-X enablement, table/PBA metadata, GPUIOV interrupt enable/status bits, mailbox transmit/receive validity and acknowledgement bits.
- Error reporting state: AER correctable and uncorrectable status, masks, severity, first-error pointer, ECRC enablement, and header/TLP prefix log DWORDs.
- Translation and isolation state: ACS redirect/isolation controls, ATS enablement and STU, PRI enable/reset/status, PASID enablement and width, multicast receive/block vectors, and ARI function grouping.
- Virtualization state: SR-IOV VF enablement, VF migration metadata, VF counts and strides, VF BARs, GPUIOV VF framebuffer allocation, PF/VF mailbox state, scheduler offsets, context location/offset, and P2P-over-XGMI enablement.
- Power and latency metadata: LTR latency values/scales, DPA capability/status/control/substate allocation, PCI power-management capability/status/control, and power budget fields.

The field masks use literal hexadecimal constants with `L` suffixes and cover 8-bit, 16-bit, and 32-bit register fields. Some full-register payload fields intentionally have `0xFFFFFFFFL` masks and shift `0x0`.

## Dependencies

Known direct include users in this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`

The companion offset header is required to locate the registers whose fields are described here. In this generated register family, offsets commonly use names like `cfgBIF_CFG_DEV0_EPF1_0_*` or `cfgBIF_CFG_DEV0_EPF2_0_*` in `nbio_2_3_offset.h`, while this chunk supplies the bit positions and masks.

Consumers also depend on AMDGPU/NBIO register access helpers and macro conventions that combine register offsets with masks and shifts. The chunk does not define those helpers, but its names must match the token-pasting and field-selection patterns used by `nbio_v2_3.c`, SR-IOV/MxGPU code, and SMU power-management code.

Neighbor generated NBIO headers such as `nbio_7_2_0_sh_mask.h` and `nbio_7_4_offset.h` expose similar GPUIOV and EPF2 register shapes for other IP versions. Those files are useful for comparison, but this chunk is the NBIO 2.3 contract and should not be mechanically replaced with a different IP version's constants.

## Risks And Invariants

- Exact generated-name fidelity is the main invariant. Renaming or reformatting a macro can break token-pasting consumers even when the numeric value is unchanged.
- Shift/mask pairs must remain consistent. For a single-bit field, `MASK` should normally be `1 << SHIFT`; for multi-bit fields the low bit of the mask should match the shift and the width must match the hardware spec.
- Some fields intentionally use nested names ending in `MASK`, producing identifiers such as `...__DLP_ERR_MASK_MASK`. These are generated field-mask macros for a hardware field named `DLP_ERR_MASK`, not duplicate mistakes.
- The chunk starts and ends mid-register-family. Line 7406 contains only the final masks for `LINK_CAP` from an earlier chunk; line 9850 ends before the remaining `DEVICE_CNTL` masks. Pair-count or block-completeness checks must account for neighboring chunks.
- GPUIOV mailbox and interrupt fields are sensitive virtualization surfaces. Incorrect masks can acknowledge, miss, or spuriously enable PF/VF events, including command-complete, hang recovery, FLR-needed, VM-busy transition, and mailbox-valid/ack events.
- SR-IOV, ACS, ATS, PRI, PASID, ARI, and P2P-over-XGMI fields affect isolation and address-translation behavior. A bad field definition can compile cleanly but weaken device isolation or break VF provisioning.
- AER status, mask, and severity fields use parallel register layouts. Copy/paste errors across status/mask/severity groups are easy to miss because the macro names differ while the bit positions often match.
- Repeated lane and VF blocks are regular but not interchangeable. Lane 0-15 equalization/margining macros and VF0-VF30 framebuffer macros must preserve instance numbers exactly.
- Full-register payload masks such as scheduler DWORDs, header logs, TLP prefix logs, BAR values, and MC vectors should not be narrowed by generic field-width assumptions.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `BIF_CFG_DEV0_EPF1_0_LINK_CAP`, including the shift definitions and earlier masks for the same register that this chunk completes.
- The following chunk contains the remaining `BIF_CFG_DEV0_EPF2_0_DEVICE_CNTL` masks and the rest of the EPF2 PCIe capability/configuration field definitions.
- Absolute register addresses are outside this chunk and require the matching NBIO 2.3 offset header and any base-address/PCI-config access conventions used by the caller.
- Default reset values are outside this chunk and would need the matching NBIO default header or ASIC register database.
- Runtime semantics, locking, polling, write-one-to-clear behavior, posted-write ordering, and reset sequencing cannot be proven from this data-only header; they must be resolved in the NBIO, MxGPU, SR-IOV, and SMU consumers.
- The generator source for this ASIC register map is not visible here, so authoritative explanations for reserved gaps, duplicated layouts, and IP-version differences remain external.
