# Chunk Research: chunk_c6208f9b77af_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`
Line range: 2430-4642

## Scope

This chunk is the tail of the generated NBIO 7.0 register-offset header. It is C preprocessor data only: it defines symbolic register/config-space offsets and `_BASE_IDX` selectors, plus the final `#endif` for the header guard. There are no functions, structs, enums, inline helpers, or executable statements.

The range begins in the middle of the `cfgBIFPLR0_0` PCIe root-port config-space block, starting at PCIe secondary/link/lane capability offsets. It then defines complete repeated `cfgBIFPLR1_0` through `cfgBIFPLR6_0` PCIe root-port config blocks, debug-port registers, a large IOMMU L2 MMIO register map, NBIF/BIF/RCC/SYSHUB/GDC register groups, a small MSI-X table block, indirect SYSHUB registers, and the header close.

## APIs And Data Defined

- `cfgBIFPLR0_0_*` tail macros cover PCIe secondary enhanced capability, link control 3, lane error/equalization controls for lanes 0-15, ACS, multicast, L1 PM substate, DPC/root-port PIO logging, and ESM capability/status/control registers at byte offsets `0x0270` through `0x03ec`.
- `cfgBIFPLR1_0_*` through `cfgBIFPLR6_0_*` each define 169 PCI configuration-space offsets for root-port-like BIFPLR instances. Each repeated block includes standard PCI header fields, bridge window registers, interrupt/bridge controls, PMI, PCIe capability, MSI, SSID, MSI mapping, vendor-specific capability, VC resources, device serial number, AER, secondary PCIe capability, lane equalization, ACS, multicast, L1 PM substate, DPC/root-port PIO logs, and ESM registers.
- `mmport_[a-d]_{addr,data_lo,data_hi}` under `nbio_dbgu0_dbgudec` define four debug port address/data register triplets with `_BASE_IDX 1`.
- `mmIOMMU_*` and `mmSMI_*` under `nbio_iohub_iommu_l2mmio_l2mmiocfg` define the largest block in this chunk. It covers IOMMU device table, command/event/PPR/GA log bases, exclusion ranges, EFR/control/status, MSI capability and MSI address/data, MARC base/relocation/length ranges, command/event/PPR/GA buffer head/tail pointers, autoreply/overflow controls, counter configuration, counter bank locks, and counter/PASID/domain/device-id match/report registers for banks 0 and 1.
- `mmMM_INDEX`, `mmMM_DATA`, and `mmMM_INDEX_HI` define an NBIF PF/VF indirect MMIO window.
- `mmSYSHUB_*`, `mmPCIE_INDEX*`, and `mmPCIE_DATA*` define system decode and PCIe indirect-access windows, plus SBIOS/BIOS scratch registers, BIF interrupt controls, and GFX MMIO register CAM/remap controls.
- `mmRCC_*`, `mmEP_PCIE_*`, `mmDN_PCIE_*`, `mmPCIE_*`, and `mmLTR_*` define RCC strap, endpoint, downstream, downstream-port, config aperture, peer, requester ID, LTR, and arbitration/control registers. `mmRCC_IOV_FUNC_IDENTIFIER` is guarded by `#ifndef`, so this header only defines it when a prior include has not already supplied it.
- `mmBIF_*`, `mmBUS_CNTL`, `mmBX_*`, `mmINTERRUPT_*`, `mmBACO_CNTL`, `mmMEM_TYPE_CNTL`, `mmSMU_BIF_*`, `mmDOORBELL_*`, `mmHDP_*`, `mmGPU_HDP_*`, `mmREMAP_*`, and `mmMAILBOX_*` define BIF/NBIF control, reset, interrupt, doorbell, HDP flush/coherency, BACO, VDDGFX aperture, ring-buffer, GPUIOV, and mailbox offsets.
- `mmNGDC_*`, `mmSHUB_REGS_IF_CTL`, `mmATDMA_MISC_CNTL`, `mmS2A_MISC_CNTL`, and `mmGDC_PG_MISC_CNTL` define GDC/SHUB/doorbell-range and miscellaneous control registers.
- `mmGFXMSIX_*` defines three graphics MSI-X vectors, each with address low/high, message data, and control offsets, plus `mmGFXMSIX_PBA`.
- `ixSYSHUB_MMREG_IND_*` defines indirect SYSHUB register offsets for SOCCLK/SHUBCLK deep-sleep and QoS controls, clock-gating/idle/timer state, scratch and client masks, NIC400 function-modification registers, and bus-matrix issue settings.

## Control Flow

There is no runtime control flow in this chunk. The only conditional control is preprocessor-level: `mmRCC_IOV_FUNC_IDENTIFIER` and its `_BASE_IDX` are emitted only if `mmRCC_IOV_FUNC_IDENTIFIER` is not already defined before this point.

The implied consuming flow is compile-time:

1. AMDGPU/NBIO code includes this generated offset header with matching mask/shift headers.
2. Driver code references a `cfg*`, `mm*`, or `ix*` symbol directly, or constructs one through register-table/token-pasting helpers.
3. Register access helpers combine the numeric offset with the selected base aperture indicated by `_BASE_IDX`, or use an indirect index/data pair.
4. Runtime hardware reads/writes then affect PCIe config space, IOMMU state, NBIF/BIF/RCC controls, doorbells, HDP flushes, mailbox state, GDC/SYSHUB state, or MSI-X vector programming.

Because the file is a generated address map, wrong constants change hardware targets without changing C control flow.

## State And Data Effects

- This chunk has no mutable software state and performs no reads or writes by itself.
- `cfgBIFPLR*` constants address PCIe configuration-space state. Consumers can read identity/capability/status registers and program command, bridge windows, MSI, link controls, ACS/multicast, DPC, L1 PM substate, and error-reporting registers.
- IOMMU constants address security and translation-related state: device table base, command/event/PPR/GA queues, exclusion windows, MSI routing, status/error reporting, MARC windows, and performance counters/match filters.
- Indirect windows are stateful from the consumer's perspective. Index registers such as `mmMM_INDEX`, `mmMM_INDEX_HI`, `mmPCIE_INDEX`, `mmPCIE_INDEX2`, `mmSYSHUB_INDEX`, and `mmSYSHUB_INDEX_OVLP` select a target; paired data registers access that target. Ordering and serialization are required outside this header.
- `_BASE_IDX` values select different address-base tables. This chunk uses base indices 0, 1, 2, and 3; the same numeric offset can be valid in different bases for unrelated registers.
- Several duplicate numeric offsets are intentional because different address blocks and base indices reuse local offsets. PCI layout aliases also appear, for example `cfgBIFPLR*_MSI_MSG_ADDR_HI` and `cfgBIFPLR*_MSI_MSG_DATA` both at `0x00a8`.
- The final `#endif` closes the header guard opened before this chunk; this chunk is not a standalone include file.

## Dependencies

- Primary consumers are AMDGPU NBIO 7.0, PCIe, BIF/RCC, IOMMU, SR-IOV/GPUIOV, GDC/SYSHUB, doorbell, HDP flush, mailbox, interrupt, reset, and power-management code.
- Bit semantics depend on the matching NBIO 7.0 mask/shift headers and hardware-generated register database; this offset header supplies addresses only.
- Register access depends on AMDGPU helper APIs that understand `cfg*` PCI config offsets, `mm*` MMIO offsets plus `_BASE_IDX`, and `ix*` indirect SYSHUB offsets.
- The BIFPLR blocks depend on standard PCI/PCIe capability layout for header, bridge, MSI, AER, ACS, multicast, DPC, L1 PM substate, and lane equalization register interpretation.
- Neighbor chunks before line 2430 define the license, include guard, earlier address blocks, and the beginning of `cfgBIFPLR0_0`. There is no later chunk for this file because line 4642 is the file end.
- Any token-pasting register tables depend on exact macro names and instance numbering such as `cfgBIFPLR6_0_*`, `mmIOMMU_MMIO_COUNTER_BANK_1_CNT_3_1`, and `ixSYSHUB_MMREG_IND_NIC400_4_AMIB_0_FN_MOD`.

## Risks And Invariants

- Generated-map fidelity is the key invariant. Editing a literal or `_BASE_IDX` can silently redirect MMIO/config access to a different hardware register.
- Do not deduplicate by numeric offset alone. Offsets are local to address blocks and base indices, and some aliases are PCI-defined overlays.
- The six complete `cfgBIFPLR1_0` through `cfgBIFPLR6_0` blocks are highly regular. A consumer may assume identical layout across these instances, but the chunk begins with only the tail of `cfgBIFPLR0_0`, so chunk-local comparisons must account for the cross-chunk start.
- IOMMU counter registers switch base index by bank: bank 0 counters use `_BASE_IDX 2` with high offsets around `0xf2e0`-`0xf3ab`, while bank 1 counters use `_BASE_IDX 3` with low offsets around `0x0000`-`0x00cb`. Treating the numeric offset without the base index is unsafe.
- Access width matters. `cfgBIFPLR*` includes byte, word, and dword PCI config offsets; many `mm*` offsets are register-index units tied to AMDGPU access helpers rather than byte addresses.
- `mmRCC_IOV_FUNC_IDENTIFIER` being conditionally defined means include order can affect whether this file contributes that macro. Consumers should not rely on this header overriding an existing definition.
- BIF/RCC/HDP/doorbell/mailbox registers can affect reset state, interrupt delivery, coherency flushes, virtualization routing, and host/GPU communication. Incorrect writes have larger side effects than ordinary status reads.
- The closing `#endif` means any automated chunk extraction that omits earlier guard context cannot be compiled as-is.

## Unresolved Cross-Chunk References

- The source lines before 2430 contain the header prologue and the start of `cfgBIFPLR0_0`; this chunk only sees that block's extended-capability tail.
- Field masks, shifts, reset values, and access permissions for every register are outside this chunk.
- Actual call sites and helper semantics for `_BASE_IDX`, indexed `mm*` windows, and indirect `ixSYSHUB_MMREG_IND_*` registers are outside this chunk.
- The mapping from `_BASE_IDX` values 0-3 to concrete MMIO apertures is not visible here.
- The hardware meaning of reserved-looking names such as `mmNGDC_RESERVED_*`, `mmEP_PCIEP_RESERVED`, and several NIC400 function-modification registers requires neighboring generated headers or hardware documentation.
