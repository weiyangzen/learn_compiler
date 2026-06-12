# Chunk Research: chunk_7a3a3749cd74_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 73236-75649

## Scope And Role

This chunk is a generated AMDGPU NBIO 7.0 register field mask header slice. It contains only C preprocessor definitions and comment markers for hardware register bitfields. There are no functions, structs, variables, branches, loops, or runtime statements in this range.

The visible API is a macro namespace used by AMD GPU PCIe/NBIO code when composing, clearing, or decoding register fields. The chunk contains 2,169 `#define` entries: 1,082 `__SHIFT` constants and 1,087 `_MASK` constants. The mismatch is intentional for this slice because the first six lines are the mask tail of `BIFP6_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES`, and the final line is only the shift half of `NB_PCIE0SHADOW0_IO_BASE_LIMIT_HI`.

The range starts in the middle of the preceding LTR threshold register's masks, then covers a large BIFP6 PCIe link-control/status block, the `nbio_pcie0_pciedir` address block, software reset/clock/power/LNC/SMU-related fields, a northbridge config-space shadow block, an IOMMU shadow block, and the beginning of the PCIE0 shadow config block.

## APIs And Data Defined

The exported constants follow the generated AMD register convention:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a field.
- `REGISTER__FIELD_MASK` gives the bit mask to isolate or update the field.
- Comment markers such as `//BIFP6_PCIE_LC_CNTL` or `// addressBlock: nbio_pcie0_pciedir` identify the register or generated address block whose fields follow.

Major macro families visible in this chunk include:

- `BIFP6_PCIE_LC_*` link-control definitions: `LC_CNTL`, `LC_TRAINING_CNTL`, `LC_LINK_WIDTH_CNTL`, `LC_N_FTS_CNTL`, `LC_SPEED_CNTL`, `LC_STATE0` through `LC_STATE5`, `LC_CNTL2` through `LC_CNTL7`, link bandwidth change, CDR, lane control, equalization coefficient forcing, best equalization settings, link management status/mask/control, strap fields, L1 PM substates, port order, BCH ECC, HPGI, host counter descriptor, and TX clock performance count control.
- `PCIE_*` definitions under `nbio_pcie0_pciedir`: scratch/reserved words, RX NAK counters, PCIe control and configuration controls, TX tracking address/control, bandwidth-by-unit ID, CNTL2/RX_CNTL2, TX F0 and SWUS attributes, CI/bus controls, LC state/status registers, write-protect control, last TLP capture words, I2C access, config and low-power controls, packet-buffer/decoder/misc status, RX advertisement, sideband controls, CLKREQ mapping, SDP slave attribute controls, performance event selectors and counters, PRBS controls/status/pattern/counters, and 16 per-lane PRBS error counters.
- `SWRST_*` definitions: command status, general control, command words, root/software-reset control words 0 through 6, and endpoint command/control fields.
- Clock, power, SMU, and link counter definitions: `CPM_CONTROL`, SMN aperture IDs, RSMU master/slave/power-gating/timer controls, `LNCNT_*` counters and weights, SMU/HP status and interrupt signaling, `PCIE_PGMST_CNTL`, `PCIE_PGSLV_CNTL`, and fenced SMU PCIe registers.
- `NB_NBCFG1_*` config definitions under `nbio_iohub_nb_nbcfg_nb_cfgdec`: vendor/device IDs, command/status, class/revision/header/cache/latency, adapter IDs, PCI control and arbitration, SMN index/data windows 0 through 6 with extension registers, scratch registers, DRAM slot base/top-of-DRAM fields, index/data mutexes, and NB performance counter control.
- IOMMU shadow definitions under `nbio_iohub_nb_iommushadow_iommushadow_cfgdecp`: IOMMU MMIO enable and IOMMU capability base low/high address fields.
- Beginning of `NB_PCIE0SHADOW0_*` definitions under `nbio_iohub_nb_PCIE0shadow0_pcieshadow_cfgdecp`: command enables, secondary/subordinate bus numbers, IO base/limit, memory base/limit, prefetchable memory base/limit, upper prefetch base/limit, and the first shift for high IO base/limit.

## Control Flow

There is no direct control flow. The preprocessor constants become inputs to runtime control flow elsewhere in the driver.

The implied external flow is typical register read/modify/write sequencing: downstream AMDGPU code includes this header and a companion address header, reads a 32-bit or 16-bit register, clears a `_MASK`, shifts a value by the matching `__SHIFT`, writes the result, or polls status masks. Link-training, reset, PRBS, PM, IOMMU, and config-space fields in this chunk all require external ordering and timeout logic that is not represented here.

The chunk itself is structurally ordered by generated register blocks. It proceeds from BIFP6 link control into PCIe direct registers, then software reset and NBIO sideband/control blocks, then NB config-space shadows, IOMMU shadows, and PCIE0 bridge shadow registers.

## State And Data Effects

This chunk mutates no software state by itself. It describes hardware state encoded in NBIO/PCIe registers:

- PCIe link training and power-management state: L0s/L1/L23 behavior, link reset, PM acknowledgements, L1 immediate acknowledge, ASPM/PMI controls, target link speed overrides, hardware/software speed-change gating, link-width renegotiation, upconfigure support, FTS counts, CDR controls, lane enable/reversal, equalization request/coefficients, L1 PM substates, and link-management interrupts or masks.
- PCIe transaction and fabric state: NAK counters, config-control behavior, TX tracking address/status, bandwidth accounting by unit ID, CI and bus controls, last TLP capture registers, RX advertisement, sideband port mappings, SDP attributes, and write-protect state.
- Performance and PRBS state: multiple clock-domain performance selector/counter pairs, event port selectors, PRBS clear/status/free-run/misc/user-pattern fields, bit counters, and per-lane PRBS error counters.
- Reset and clock/power state: software reset command/status fields, reset delay and target fields for root/endpoint controls, clock power management, RSMU power gating, BIOS timer controls, and SMU/HP command or interrupt status propagation.
- NB config and SMN aperture state: PCI configuration identity/class/command/status fields, adapter/subsystem IDs, PCI control and arbitration bits, DRAM aperture fields, SMN index/data indirect access windows, scratch registers, mutex unlock bits, and NB performance counter control/reset/shadow timing.
- IOMMU and PCIE0 shadow config state: IOMMU enable/base-address fields and bridge-like PCIe shadow command, bus-number, IO/memory, and prefetchable window fields.

Masks range from narrow single-bit flags to full `0xFFFFFFFFL` data/address fields. Several bridge/config fields use 16-bit-style masks, while many PCIe and NBIO control fields use full 32-bit masks.

## Dependencies

This header slice depends on surrounding generated AMD ASIC register files for complete use:

- Companion NBIO 7.0 offset/address headers provide register addresses or indices. This `_sh_mask` file only defines field shifts and masks.
- Downstream AMDGPU register helpers perform the actual read, modify, write, polling, and indirect SMN/config access operations.
- Other chunks of `nbio_7_0_sh_mask.h` provide adjacent definitions that are cut by this line range, including the start of `BIFP6_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES` before line 73236 and the remainder of `NB_PCIE0SHADOW0_IO_BASE_LIMIT_HI` after line 75649.
- Runtime behavior depends on hardware concepts not documented in this header: PCIe LTSSM/link training, ASPM and L1 substates, PRBS test modes, software reset sequencing, SMN indirect windows and mutexes, NB config-space shadows, IOMMU capability base programming, and SMU/RSMU coordination.

No local includes, typedefs, helper functions, or conditional compilation blocks appear in this requested line range.

## Risks And Invariants

- These macros are hardware contract data. A wrong shift, mask, suffix, or register prefix can compile cleanly while causing silent hardware misprogramming.
- Shift and mask pairs must remain synchronized. Most complete field definitions in this chunk use one `__SHIFT` and one `_MASK`; tooling should flag the deliberate boundary exceptions rather than treating them as local corruption.
- The chunk begins with only masks for `BIFP6_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES`, so a consumer looking only at this chunk cannot see the matching shifts for LTR snoop/nonsnoop value, scale, and required bits.
- The chunk ends after `NB_PCIE0SHADOW0_IO_BASE_LIMIT_HI__IO_BASE_31_16__SHIFT`; the matching mask and likely IO limit high field are outside the range.
- Reset, link training, speed change, ASPM, L1 substate, equalization, PRBS, and IOMMU fields have hardware ordering requirements that are not encoded by the constants. Callers need external sequencing, waits, and access-mode knowledge.
- Many fields are status, interrupt, mask, clear, or write-one-to-clear candidates by name, but the header does not specify read-only/sticky/self-clearing semantics.
- Multiple similarly named blocks exist with different prefixes: `BIFP6_PCIE_*`, generic `PCIE_*`, `NB_NBCFG1_*`, and `NB_PCIE0SHADOW0_*`. Copying a field name between namespaces can accidentally target a different register block.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` should be treated as unsigned register bit patterns by consumers; storing them in signed or narrow integer types can produce truncation or sign-related bugs.
- SMN index/data and mutex definitions imply shared indirect register windows. Correct locking/ownership policy is outside this header and must be handled by runtime code.

## Unresolved Cross-Chunk References

- The register marker and `__SHIFT` definitions for `BIFP6_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES` are immediately before this chunk.
- Later lines are needed to complete `NB_PCIE0SHADOW0_IO_BASE_LIMIT_HI` and likely continue the PCIE0 shadow bridge configuration window.
- Address macros for all registers in this range are absent here and must be resolved in the matching NBIO 7.0 address/offset header.
- Access modes, reset values, sticky-bit behavior, and reserved-bit write requirements are not visible in this mask-only generated slice.
- Runtime code that uses these macros, including register helper calls, polling loops, reset orchestration, link-training policy, IOMMU setup, and SMN mutex handling, lives outside this chunk.
