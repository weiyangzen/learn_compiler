# Chunk Research: chunk_49c8db5e4a92_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`  
Line range: 7391-10029

## Scope

This chunk is a middle slice of the generated AMD NBIF 6.3.1 register offset header. It contains preprocessor constants only: symbolic `reg...` register-offset macros and companion `reg..._BASE_IDX` macros. There are no functions, structs, enums, local variables, conditionals, loops, includes, or executable statements in this range.

The range starts inside the already-open `// addressBlock: nbif_bif_misc_bif_misc_regblk` block from earlier lines, covers several complete NBIF/RCC/BIF/GDC address blocks, then covers repeated SR-IOV virtual-function register windows for VF0 through VF11 and the beginning of VF12. The final requested line is `regBIF_BX_DEV0_EPF0_VF12_MM_DATA`; its `_BASE_IDX` companion and later VF12/RCC blocks are outside this chunk.

Within lines 7391-10029 there are 2,367 `#define` lines: 1,184 register-offset macros and 1,183 `_BASE_IDX` macros. The one unmatched visible pair is the terminal `regBIF_BX_DEV0_EPF0_VF12_MM_DATA`, whose `_BASE_IDX` appears after the requested range.

## APIs And Exports

The exported API surface is macro-only:

- `reg<NAME>` maps a generated symbolic register name to a register offset value.
- `reg<NAME>_BASE_IDX` maps that register to a generated base-index selector used by AMDGPU register access helpers.
- `// addressBlock:` and `// base address:` comments describe generated hardware grouping but do not create C symbols.

Visible address-block coverage:

- Lines 7391-7540: tail of `nbif_bif_misc_bif_misc_regblk`, base `0x10100000`, `_BASE_IDX == 5`. The visible tail includes BIFC performance counters, NBIF register-interface error control, SDP and power-gating controls, SMN master endpoint controls, self-ring controls, strap/pending/D-state controls, GMI WRR weights, power-break request, atomic/DMA/PASID error logs, virtual-wire controls, MGCG/deep-sleep controls, SHUB timeout detector controls, pool-credit allocation registers, high perf-counter halves, common count enable/value, and A2S controls.
- Lines 7543-7568: `nbif_bif_ras_bif_ras_regblk`, base `0x10100000`, 12 registers for BIFL RAS central control/status, four RAS leaf controls, four RAS leaf statuses, IOHUB RAS interrupt handling, and RAS virtual-wire from IOHUB.
- Lines 7571-7774: RCC device/downstream/endpoint blocks under base `0x10120000`. These include `regRCC_DWN_DEV0_2_*`, `regRCC_DWNP_DEV0_2_*`, `regRCC_EP_DEV0_2_*`, and `regRCC_DEV0_*` offsets for PCIe scratch/control/config, error, hotplug, link-speed, lane, vendor-specific, atomic/completion, requester, and arbitration state.
- Lines 7775-8140: BIF_BX system, PF, BIF, and PF/VF decode blocks under base `0x10120000`. These define indirect MMIO windows, doorbell aperture high/low/mask controls, scratch registers, SMA/doorbell/HDP/TLB/interrupt/vga/system-device controls, BIF_BX straps, AXI client responses, ordering/poison status, interrupt control, BME/atomic/doorbell/HDP flush/mailbox/VMHV offsets, and RSMU index/data windows.
- Lines 8141-8234: `nbif_rcc_strap_BIFDEC1:1`, base `0x10120000`, with RCC strap offsets for BIF straps, PCIe straps, device/function strap ranges, and several EPF0/EPF1 strap groups.
- Lines 8235-8616: GDC blocks under base `0x1400000`. These include DMA SION and HST SION client burst/credit/control registers, GDC interface/TLB/perf/ATDMA controls, GDC RAS response and leaf controls/statuses, SHUB reset and FLR reset controls, S2A doorbell/interrupt/flush/status controls, and A2S tag/control allocation registers.
- Lines 8617-8630: `nbif_syshub_mmreg_syshubdirect`, base `0x1400000`, with HST clock switch/status and NIC400 function-modification offsets.
- Lines 8631-9974: repeated VF windows for VF0 through VF11, all with comment base `0x0`. For each VF, the generated sequence contains a BIF_BX `BIFPFVFDEC1` group, a BIF_BX `SYSPFVFDEC` group, an RCC `BIFPFVFDEC1` group, and an RCC `BIFDEC2` MSI-X table group.
- Lines 9975-10029: start of the VF12 repeat. This chunk includes the complete VF12 BIF_BX `BIFPFVFDEC1` group and the first two register macros of the VF12 BIF_BX `SYSPFVFDEC` group.

The repeated VF register shapes are consistent:

- BIF_BX VF `BIFPFVFDEC1` groups expose 23 register offsets per complete VF: BME status, atomic error log, doorbell GPA aperture high/low/control, HDP coherency flush/invalidate controls, GPU HDP flush request/done, BIF transaction pending, transmit and receive mailbox dwords 0-3, mailbox control/interrupt control, and `BIF_VMHV_MAILBOX`. These use `_BASE_IDX == 2`.
- BIF_BX VF `SYSPFVFDEC` groups expose `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` for complete visible VFs. These use `_BASE_IDX == 0`.
- RCC VF `BIFPFVFDEC1` groups expose five offsets per complete visible VF: `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER`. These use `_BASE_IDX == 2`.
- RCC VF `BIFDEC2` groups expose four MSI-X vectors plus a PBA per complete visible VF: each vector has address low, address high, message data, and control offsets, followed by `GFXMSIX_PBA`. These use `_BASE_IDX == 3`.

## Control Flow

There is no runtime control flow in this chunk. The generated source order is declarative:

1. Optional address-block comments identify the logical hardware decode block and nominal base address.
2. Register-offset macros are emitted in hardware-register order, with gaps where the hardware map has reserved or absent addresses.
3. Each register macro is normally followed immediately by a matching `_BASE_IDX` macro.
4. Large PF/VF sections repeat the same macro shape for increasing VF numbers.

Runtime behavior is external. AMDGPU code includes this header, chooses a register macro appropriate for NBIF 6.3.1, and passes the offset/base-index pair to MMIO or indirect-register helper code. Access sequencing, read/write side effects, field extraction, and polling behavior are not represented here.

## State Model

The macros describe hardware-visible register locations, not software-owned state.

The visible `nbif_bif_misc_bif_misc_regblk` tail maps shared NBIF/BIF control state: performance counter halves and selectors, clock/power controls, SMN/SDP routing controls, self-ring/vector controls, interrupt and pending-state controls, GMI scheduling weights, PASID/DMA/atomic error reporting, virtual-wire signaling, SHUB timeout-detection registers, pool-credit allocation, and A2S interface controls.

The BIF RAS block maps reliability/error-state locations for central and leaf RAS status/control plus IOHUB RAS routing.

The RCC and BIF_BX base `0x10120000` blocks map root-complex and BIF endpoint/system state: PCIe configuration and link controls, downstream/endpoint control/status, BIF_BX indirect index/data windows, doorbell aperture setup, interrupt control/status, HDP flush coordination, BME/atomic error state, VM/HV mailbox state, and strap-derived configuration.

The GDC base `0x1400000` blocks map SION/GDC/SHUB-facing state: client burst targets, credit allocations, timeout/flow controls, RAS response handling, SHUB reset controls, S2A doorbell/interrupt/flush/status plumbing, A2S allocation controls, and direct SYSHUB/NIC400 controls.

The VF0-VF12 windows map per-virtual-function state for SR-IOV style operation. Each complete VF has BIF_BX state for doorbells, HDP coherency, pending transactions, mailbox exchange, and VM/HV signaling, plus RCC state for per-VF error logs, doorbell aperture enable, memory-size/config identifiers, and MSI-X vector/PBA programming.

## Dependencies

This chunk has no local `#include` directives or C-level dependencies inside the requested range. Its practical dependencies are external:

- Earlier lines in `nbif_6_3_1_offset.h` provide the file prologue, include guard, and the `nbif_bif_misc_bif_misc_regblk` block comment whose tail begins this chunk.
- Later lines in the same file complete the VF12 `SYSPFVFDEC` block and continue subsequent VF12/RCC blocks.
- Companion NBIF 6.3.1 shift/mask headers are needed to interpret bit positions, masks, access widths, and field meanings for these offsets.
- AMDGPU register access helpers consume the `reg...` and `_BASE_IDX` constants; this header only supplies generated addresses.
- Hardware register metadata is the source of truth for the `addressBlock`, base address, offset, and base-index values.
- Driver code that handles SR-IOV/PF/VF setup, PCIe/RCC control, doorbells, HDP flushes, RAS, and MSI-X programming supplies all ordering and access semantics.

## Risks And Fragility

- Boundary incompleteness: line 7391 is not an address-block boundary. The visible first macros are inside `nbif_bif_misc_bif_misc_regblk`; earlier macros and the block marker are outside this chunk.
- Boundary incompleteness at the end: VF12 `SYSPFVFDEC` is cut after `MM_DATA`. The matching `MM_DATA_BASE_IDX`, `MM_INDEX_HI`, and later VF12 RCC/MSI-X groups are outside the requested range.
- The repeated VF windows are mechanically similar but not interchangeable at the symbol level. Manual copy/paste between `VF0` through `VF12` names can silently target the wrong virtual function.
- The same offset values recur across VFs and decode windows because each VF block is a separate generated namespace. Consumers must use the correct macro name and base-index context rather than assuming global uniqueness of numeric offsets.
- `_BASE_IDX` values vary by decode path: shared NBIF/RCC/GDC blocks in this slice mostly use `5`, BIF_BX/RCC PF/VF decode uses `2`, system PF/VF MM index/data uses `0`, and MSI-X table/PBA groups use `3`. Mixing a register offset with the wrong base index would produce incorrect access behavior.
- Address-block `base address` comments are informative and are not compiled into access expressions. Recomputing addresses from comments instead of using the generated AMD register framework risks double-applying or omitting decode offsets.
- This header does not encode register permissions or side effects. Error logs may be latched or clear-on-write, HDP flush registers require ordering/polling, mailbox registers require producer/consumer protocol, and MSI-X vector/PBA registers have interrupt-delivery semantics that are not visible here.
- Generated offsets can be ASIC-revision specific. Similar names in other NBIF revisions should not be assumed to share these numeric values or base-index selectors.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `nbif_bif_misc_bif_misc_regblk`, including its first register offsets and the address-block marker at line 7331, is outside this range.
- Previous chunk: file license, include guard, and earlier NBIF address blocks are outside this range.
- Next chunk: VF12 `SYSPFVFDEC` completion and VF12 RCC `BIFPFVFDEC1`/`BIFDEC2` MSI-X offsets are outside this range.
- Companion files: bitfield shift/mask definitions, reset values, field enums, and access attributes must be resolved in matching generated NBIF 6.3.1 headers or hardware documentation.
- External driver code: call sites that use these macros for RAS handling, PCIe/RCC setup, GDC/SION controls, SR-IOV VF mailbox handling, HDP flushing, and MSI-X programming are not visible in this chunk.
- Hardware metadata: the semantic meaning of `BASE_IDX` values `0`, `2`, `3`, and `5` is assumed to be defined by the AMD register access framework and generator inputs, not by this header slice.
