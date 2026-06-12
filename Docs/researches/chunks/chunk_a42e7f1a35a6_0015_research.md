# Chunk Research: chunk_a42e7f1a35a6_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`  
Line range: 34766-37235

## Scope

This chunk is a generated-style AMD NBIO 7.9.0 shift/mask header segment. It contains C preprocessor `#define` constants only; there are no functions, types, variables, includes, or executable statements.

The range starts at the tail of `BIF_CFG_DEV0_EPF0_VF5_PCIE_ARI_CNTL`, then contains the full PCI configuration field masks for `BIF_CFG_DEV0_EPF0_VF6_*` and `BIF_CFG_DEV0_EPF0_VF7_*`. It then covers repeated SR-IOV virtual-function BIF/RCC register masks for VF0, VF1, and VF2, and ends after the first few `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG` shift definitions.

Major visible address blocks:

- `aid_nbio_nbif0_bif_cfg_dev0_epf0_vf6_bifcfgdecp`
- `aid_nbio_nbif0_bif_cfg_dev0_epf0_vf7_bifcfgdecp`
- `aid_nbio_nbif0_bif_bx_dev0_epf0_vf[0-2]_BIFPFVFDEC1`
- `aid_nbio_nbif0_bif_bx_dev0_epf0_vf[0-2]_SYSPFVFDEC`
- `aid_nbio_nbif0_rcc_dev0_epf0_vf[0-2]_BIFPFVFDEC1`
- `aid_nbio_nbif0_rcc_dev0_epf0_vf[0-2]_BIFDEC2`
- Beginning of `aid_nbio_nbif0_bif_bx_dev0_epf0_vf3_BIFPFVFDEC1`

## APIs And Macro Surface

The public surface is macro-only. Each hardware register field is represented by generated constants using the usual AMDGPU register-header convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers pair these masks with matching NBIO 7.9.0 register offset/address definitions from sibling generated headers and with AMDGPU bitfield helpers or manual shift/mask operations.

The VF6 and VF7 PCI configuration portions expose field masks for standard and extended PCIe capability-space registers:

- Basic PCI config header fields: vendor/device ID, command/status, revision/class/interface IDs, cache line, latency, header/BIST, six BARs, CardBus CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability list entries, device capabilities/control/status, link capabilities/control/status, second-generation device/link capability-control-status registers, and function-level reset related bits.
- MSI and MSI-X fields: MSI enable, multiple-message capability/enable, 64-bit address capability, per-vector mask capability, MSI address/data/mask/pending registers, MSI-X table/PBA offsets and BAR indicators, table size, function mask, and MSI-X enable.
- Vendor-specific, AER, ATS, and ARI extended capability fields: capability IDs/versions/next pointers, vendor-specific header sizing, uncorrectable/correctable error status/mask/severity bits, AER control/logging fields, ATS queue/page/global-invalidate/relaxed-ordering and enable fields, and ARI next-function/function-group controls.

The VF0-VF2 `BIF_BX` portions expose per-virtual-function BIF control/status surfaces:

- BME and atomic error logging: `DMA_ON_BME_LOW`, clear bits, unsupported atomic request classifications, and corresponding clear bits.
- Doorbell aperture controls: high/low GPA aperture base and aperture enable/mode/size.
- HDP coherency controls and GPU HDP flush request/done bitmaps. The request/done registers include CP0-CP9, SDMA0-SDMA1, and reserved engine bits through bit 31.
- Transaction and address translation status/control: master/slave transaction-pending bits and `NBIF_GFX_ADDR_LUT_BYPASS`.
- Mailbox transport/receive buffers: transmit and receive DWORD0-DWORD3 message buffer data, valid/ack handshakes, interrupt enables, and compact VMHV mailbox data/valid/ack fields.
- Indirect MMIO aperture registers: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.

The VF0-VF2 `RCC` portions expose SR-IOV and interrupt-table related fields:

- RCC error and configuration registers: invalid SR-IOV register access status, doorbell read access status, doorbell aperture enable, config memory size/reserved values, function identifier, and IOV enable.
- GFX MSI-X table entries for vectors 0-3: low/high message address, message data, per-vector mask bit, and PBA pending bits 0-1.

## Control Flow

There is no software control flow in this header. The implied control flow is hardware programming through external MMIO/config-space readers and writers:

- PCI capability discovery follows linked capability-list fields such as `CAP_ID`, `NEXT_PTR`, extended capability `CAP_VER`, and `NEXT_PTR` for VF6/VF7.
- Configuration flows can enable or disable IO, memory, bus mastering, parity/SERR handling, interrupts, MSI, MSI-X, ATS, ARI group behavior, PCIe error reporting, relaxed ordering, no-snoop, and FLR initiation through the exposed control bits.
- Error-handling flows can read status bits from PCI status, device status, AER status, BIF atomic error logs, RCC error logs, MSI/MSI-X pending bits, mailbox valid/ack bits, and transaction-pending bits; names with `CLEAR_` or `_CLR` imply external code writes clear bits after handling.
- HDP coherency flows request per-engine flushes via `GPU_HDP_FLUSH_REQ` and poll corresponding `GPU_HDP_FLUSH_DONE` bits for CP, SDMA, and reserved engine slots.
- Mailbox flows write transmit buffer DWORDs, assert transmit valid, observe/produce ACKs, read receive buffer DWORDs, and control valid/ack interrupt generation.
- Indirect MMIO flows set `MM_INDEX`/`MM_INDEX_HI` plus aperture selection and then read or write `MM_DATA`.
- MSI-X setup flows program vector address/data/control entries and observe PBA bits.

## State Represented

The constants describe bit-level state for several independent but mechanically repeated virtual-function register groups:

- VF6/VF7 PCI identity and resource state: IDs, class codes, BARs, ROM BAR, subsystem IDs, capability pointers, and interrupt pins.
- VF6/VF7 PCIe operational state: command/status bits, payload/read-request sizes, link speed/width, link training/clock/power-management indicators, completion timeout policy, atomic-operation support/control, LTR/TPH/OBFF related capability bits, FLR support/initiation, and AER state.
- Interrupt state: MSI and MSI-X enablement, vector table/PBA locations, per-message data/masks/pending fields, RCC GFX MSI-X vector entries, and mailbox interrupt-enable bits.
- Error-reporting state: PCI status errors, AER correctable/uncorrectable error status/mask/severity, AER header/TLP prefix logs, BIF atomic unsupported-request latches, BME-low DMA latches, and RCC SR-IOV/doorbell access status.
- Virtualization state: VF0-VF2 BIF/RCC PF/VF decode controls, function identifiers, IOV enable, doorbell aperture base/size/mode/enables, config memory sizing, and mailbox state.
- Coherency and transaction state: HDP register/memory flush controls, flush request/done bitmaps, master/slave transaction-pending bits, and GFX address LUT bypass.

## Dependencies

This chunk depends on the surrounding generated ASIC register ecosystem:

- Register address/offset definitions for NBIO 7.9.0 are required to use these shift/mask constants for actual MMIO or PCI config accesses.
- AMDGPU register helper macros or equivalent local bitfield code are needed to compose values from `__SHIFT` and `_MASK` constants and to preserve unrelated bits during read-modify-write operations.
- Correctness depends on consistency with the hardware register specification and the generator that emitted repeated VF6/VF7 and VF0-VF2 blocks.
- Adjacent chunks are needed for complete boundary registers: the range starts after the first part of `BIF_CFG_DEV0_EPF0_VF5_PCIE_ARI_CNTL` and ends before the rest of `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG`.

No local C symbol dependency is introduced by this chunk itself because it defines only preprocessor constants.

## Risks

- The chunk begins mid-register. Only `ARI_FUNCTION_GROUP__SHIFT` and the masks for `BIF_CFG_DEV0_EPF0_VF5_PCIE_ARI_CNTL` are visible here; the preceding shifts and register comment are in the previous chunk.
- The chunk ends mid-register. For `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG`, only the first four status shifts are visible; clear shifts and all masks continue beyond this range.
- VF6 and VF7 PCI config blocks are large repeated macro sets. A generator mismatch, stale offset pairing, or accidental VF index substitution would compile cleanly but target the wrong virtual function.
- Many fields imply different hardware semantics that the header cannot encode: read-only status, write-one-to-clear latches, self-clearing commands, capability-only readouts, and ordinary read/write controls all appear as plain masks.
- Error, FLR, ATS, ARI, MSI/MSI-X, and bus-mastering control bits can affect device isolation, interrupt delivery, and PCIe transaction behavior. External code must validate sequencing and access rights outside this header.
- The HDP flush request/done fields expose many one-bit engine slots, including reserved engines. Writers must avoid asserting reserved bits unless hardware documentation explicitly allows it.
- `0xFFFFFFFFL` masks and high-bit masks such as `0x80000000L` rely on consumers using unsigned-width-safe operations. Sign extension or wrong access width could corrupt field extraction in less careful code.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `BIF_CFG_DEV0_EPF0_VF5_PCIE_ARI_CNTL` and confirm all visible VF5 ARI control fields.
- Previous chunks: needed to compare VF6/VF7 with VF0-VF5 PCI config blocks and confirm whether all virtual functions share identical field layouts.
- Next chunk: needed to complete `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG` and continue the VF3 PF/VF decode block.
- Next chunks: needed to determine whether VF3 and later VF BIF/RCC blocks repeat the same BME, atomic, doorbell, HDP, mailbox, MMIO, RCC, and MSI-X patterns as VF0-VF2.
- External driver users: needed to determine which fields are actively referenced by runtime code, which are present only for generated completeness, and which names correspond to write-one-to-clear or read-only hardware behavior.
