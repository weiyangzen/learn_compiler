# Chunk Research: chunk_b020f360c885_0033

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 78470-81022

## Scope

This chunk is a generated AMD NBIO 2.3 register field mask/shift header segment. It contains only C preprocessor constants of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

There are no functions, types, inline helpers, runtime branches, includes, or direct register access calls in this range. The useful API surface is the set of exported macro names consumed by driver code that packs, unpacks, clears, or tests hardware register fields.

## API Surface

The chunk exposes bitfield definitions for these visible register families:

- Tail of `BIF_CFG_DEV0_EPF0_VF29_0_*` PCI configuration masks, starting at `MSIX_MSG_CNTL` and continuing through PCIe vendor-specific, AER, ATS, and ARI capability fields at lines 78470-78729.
- Complete visible `BIF_CFG_DEV0_EPF0_VF30_0_*` PCI configuration mask set at lines 78732-79424. This includes vendor/device IDs, command/status, BARs, PCIe capability, device/link capability/control/status, MSI/MSI-X, vendor-specific capability, AER status/mask/severity, header/TLP prefix logs, ATS, and ARI fields.
- Repeated SR-IOV virtual-function register blocks for `VF0` through `VF5`, plus the beginning of `VF6`, under `BIF_BX_DEV0_EPF0_VF*_...` and `RCC_DEV0_EPF0_VF*_...` prefixes at lines 79428-81022.

The address block markers visible in the chunk are:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf30_bifcfgdecp` at line 78732.
- For each `VF0` through `VF5`: `SYSPFVFDEC`, `RCC ... BIFPFVFDEC1`, `BIF_BX ... BIFPFVFDEC1`, and `RCC ... BIFDEC2` blocks at lines 79428-80943.
- `VF6` starts with `SYSPFVFDEC`, `RCC ... BIFPFVFDEC1`, and `BIF_BX ... BIFPFVFDEC1` at lines 80946-81022, but this chunk ends before the full `VF6` block is visible.

## Register Field Groups

### VF29 PCIe capability tail

Lines 78470-78729 finish the `VF29_0` config-space definitions started in a prior chunk. Visible fields include:

- MSI-X message control, table, and pending-bit-array pointers.
- PCIe vendor-specific enhanced capability header and scratch payload fields.
- Advanced Error Reporting enhanced capability, uncorrectable error status/mask/severity, correctable error status/mask, AER control, header logs, and TLP prefix logs.
- ATS enhanced capability/capability/control fields.
- ARI enhanced capability/capability/control fields.

This section is structurally identical to the `VF30_0` PCIe capability tail that follows, suggesting generated per-VF repetition.

### VF30 PCI configuration block

Lines 78732-79424 define a full visible PCI config-space map for `BIF_CFG_DEV0_EPF0_VF30_0_*`. The macros cover:

- Standard PCI header fields: IDs, command/status, revision/class, cache/latency/header/BIST, BAR1-BAR6, CIS pointer, subsystem adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability list and core PCIe fields: capability flags, device capability/control/status, link capability/control/status, and PCIe 2.0-style device/link capability/control/status 2 registers.
- MSI and MSI-X capability fields: message control, address/data, mask/pending state, MSI-X table and PBA location.
- PCIe extended capability blocks: vendor-specific capability, AER, ATS, and ARI.

Most field masks align with standard PCIe bit positions, such as `COMMAND__BUS_MASTER_EN_MASK`, AER uncorrectable error bits, and MSI/MSI-X enable/mask bits. Consumers are expected to combine the `SHIFT` and `MASK` macros with register read/write helpers defined elsewhere.

### SR-IOV VF0-VF5 repeated runtime-control blocks

Lines 79428-80943 repeat the same layout for `VF0` through `VF5`:

- `SYSPFVFDEC`: indirect MMIO index/data registers using `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- `RCC ... BIFPFVFDEC1`: error and configuration registers including `RCC_ERR_LOG`, doorbell aperture enable, config memory size/reserved payload, and `RCC_IOV_FUNC_IDENTIFIER`.
- `BIF_BX ... BIFPFVFDEC1`: BME status, atomic unsupported-request logs with clear bits, self-ring doorbell GPA aperture base/control, HDP register/memory coherency flush controls, GPU HDP flush request/done bitmaps, transaction pending status, LUT bypass, mailbox transfer/receive buffers, mailbox handshake/control/interrupt bits, and VM/HV mailbox packed message/interrupt/ack bits.
- `RCC ... BIFDEC2`: four GFX MSI-X vector entries, each with address low/high, message data, and control mask bit, plus a four-bit GFX MSI-X PBA.

The `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` registers expose per-client bit positions such as SDMA, CP, VCN/UVD, VCE, IH, and MP client bits. Driver code must preserve the generated bit positions because these constants drive hardware-visible flush handshakes.

### VF6 partial runtime-control block

Lines 80946-81022 start the same SR-IOV layout for `VF6`. Visible definitions cover:

- `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- RCC error log, doorbell enable, config memory size/reserved, and IOV function identifier.
- BME status, atomic error log and clear bits, doorbell self-ring GPA aperture base/control, and HDP register/memory coherency flush controls.

The chunk ends after `BIF_BX_DEV0_EPF0_VF6_HDP_MEM_COHERENCY_FLUSH_CNTL__HDP_MEM_FLUSH_ADDR__SHIFT`; the matching mask and the rest of the `VF6` block are expected in the next chunk.

## Control Flow

There is no executable control flow in this chunk. Compile-time control is also absent: no `#if`, `#ifdef`, `#include`, or conditional macro definitions appear in the requested range. The only flow implied by the source is structural ordering:

1. Finish the previous `VF29_0` PCI config capability block.
2. Define the `VF30_0` PCI config block.
3. Define repeated per-VF runtime/SR-IOV blocks for `VF0` through `VF5`.
4. Start the `VF6` runtime/SR-IOV block.

Runtime behavior is external to this header. Consumers will read or write hardware registers, apply these masks, shift values into field positions, and interpret status/clear/enable bits.

## State Model

The macros describe hardware state rather than software-owned state:

- PCI config state: command bits, BAR values, capability pointers, device/link capabilities, MSI/MSI-X state, AER status/mask/severity, ATS and ARI control.
- Per-VF SR-IOV state: BME low detection and clear bits, atomic request error status and clear bits, doorbell aperture base/control, HDP coherency flush request/done state, mailbox data and handshake bits, VM/HV mailbox packed message fields, transaction pending state, and MSI-X vector/PBA state.
- Error state: AER uncorrectable/correctable status, RCC invalid SR-IOV register access, doorbell read access status, atomic unsupported-request categories, and header/TLP logs.

The clear bits embedded in some registers, especially `CLEAR_DMA_ON_BME_LOW` and `CLEAR_UR_ATOMIC_*`, imply write-one-to-clear behavior in the hardware contract, but the header itself does not enforce access semantics.

## Dependencies

Direct dependencies are minimal because this header segment only declares macros. It depends on:

- The surrounding generated register-header naming convention in `nbio_2_3_sh_mask.h`.
- Companion address/offset headers for NBIO 2.3 registers, likely used with these mask/shift definitions to locate the actual MMIO/config registers.
- AMDGPU/NBIO/SR-IOV driver code that expects these exact macro names and bit positions.
- The C preprocessor and integer literal widths. Masks use `L`-suffixed constants, so downstream code must handle them as long integer constants and cast as needed for 32-bit register operations.

## Risks

- Generated-name fragility: consumers refer to long exact macro names. Any generator drift, prefix typo, or VF index mismatch can silently break build-time symbol resolution or cause wrong-field access if a similarly named macro is used.
- Boundary truncation: this chunk begins in the middle of the `VF29_0` PCIe capability definitions and ends in the middle of the `VF6` BIF block. Whole-file analysis must merge adjacent chunks to verify no macro groups are missing or duplicated.
- Hardware semantic risk: some masks represent status, mask, severity, enable, ack, valid, pending, and clear fields with similar bit positions. Driver code must choose read/modify/write behavior according to the register semantics, not just the mask name.
- Repetition risk: `VF0` through `VF5` blocks are highly repetitive, which makes copy-generation errors difficult to spot manually. The visible pattern suggests consistency, but final validation should compare all VF blocks mechanically.
- Width risk: fields such as BARs, config memory size, message address/data, mailbox payloads, and header logs use full `0xFFFFFFFFL` masks. Consumers need to avoid shifting full-width fields incorrectly and preserve 32-bit register access boundaries.

## Unresolved Cross-Chunk References

- The `VF29_0` section visible at line 78470 is a continuation from the previous chunk. Earlier VF29 standard PCI header and initial PCIe capability fields are not visible here.
- The source likely contains address/offset definitions in a companion header or earlier/later generated files; this chunk only provides field masks and shifts.
- The `VF6` block is incomplete at line 81022. The matching `HDP_MEM_COHERENCY_FLUSH_CNTL` mask, `GPU_HDP_FLUSH_REQ/DONE`, mailbox, VM/HV mailbox, and `RCC ... BIFDEC2` MSI-X vector/PBA definitions are expected after this chunk.
- Final per-file research should reconcile this chunk with neighboring chunks to confirm the full set of virtual functions represented by the generated NBIO 2.3 register map and to determine whether `VF30_0` is the last PCI config VF while `VF6` continues a different address-block family.
