# Chunk Research: chunk_9054e273c307_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_sh_mask.h`  
Line range: 5196-7850

## Scope

This chunk is a generated-style AMD GMC 8.2 register bitfield mask header slice. It contains C preprocessor constants only: `<REGISTER>__<FIELD>_MASK`, occasional `..._MASK_MASK` names where the field itself is named `MASK`, and `<REGISTER>__<FIELD>__SHIFT`. There are no functions, structs, enums, storage definitions, loops, branches, or inline helpers in this range.

The range starts inside the `MC_XBAR_ARB_MAX_BURST` register field list at the `WR_PORT2__SHIFT` definition, so the matching `RD_PORT*`, `WR_PORT0`, `WR_PORT1`, and `WR_PORT2_MASK` entries are in the previous chunk. It then covers the end of MC crossbar FIFO monitor fields, multiple memory-controller performance counter groups, ATC/ATS/L1/L2 address translation fields, GMCON power/stutter/control fields, VM/GPUVM context and fault fields, MC VM aperture and MARC relocation fields, memory arbitration and DRAM/fusion fields, MC_GRUB fields, and MCIF writeback buffer-manager fields. The range ends with `MCIF_WB_HVVMID_CONTROL` and the file's closing `#endif`.

There are 2,653 `#define` lines in this chunk: 1,326 mask definitions and 1,327 shift definitions. The extra shift is caused by the chunk's starting boundary, which includes `MC_XBAR_ARB_MAX_BURST__WR_PORT2__SHIFT` but not its matching mask.

## APIs And Register Surface

The public API surface is the macro namespace exported by the header:

- `MC_XBAR_*`: crossbar arbitration maximum burst tail fields, FIFO monitor start/stop thresholds, trigger IDs, monitor IDs, result counters, maximum threshold reporting, and spare full-word fields.
- `MC_CITF_*`, `MC_HUB_*`, `MC_RPB_*`, `MC_MCBVM_*`, `MC_MCDVM_*`, `MC_VM_L2_*`, `MC_ARB_*`, `ATC_*`, `CHUB_ATC_*`, and `MC_GRUB_*` performance counter blocks: common low/high counter words, compare values, counter slot config fields (`PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, `CLEAR`), and result controls (`PERF_COUNTER_SELECT`, `START_TRIGGER`, `STOP_TRIGGER`, `ENABLE_ANY`, `CLEAR_ALL`, `STOP_ALL_ON_SATURATE`).
- `ATC_VM_APERTURE*` and `ATC_ATS_*`: ATC virtual-memory aperture bounds/control, ATS enable/disable and credits, debug/status/fault control, default page values, fault address/status capture, and PASID/VMID mapping visibility.
- `ATC_L2_*` and `ATC_L1*`: ATC L2 cache control/debug/status/data fields, L1 address offset, L1 read/write debug TLB selectors, and L1 read/write status and debug2 TLB fields.
- `GMCON_*`: RENG RAM indexing/data and execution controls, stutter and self-refresh controls, register-save ranges/exclusions, performance monitor controls/results, PGFSM access, masking of busy/handshake sources, low-power target, and debug state.
- `VM_*` and `MC_VM_*`: VM L2 cache controls/status, VM context control and context disable bits, dummy-page and protection fault handling, page-table base/start/end addresses, invalidate request/response bits, PRT apertures/control, fault client IDs, virtual-function framebuffer size/offsets, northbridge MMIO/PCI/TOM registers, and MARC base/relocation/length/control fields.
- `MC_ARB_HARSH_*`, `MC_ARB_GRUB_PRIORITY*`, `MC_FUS_*`, and `MC_CG_DATAPORT`: harsh arbitration group priorities and bandwidth/saturation controls, GRUB read/write priorities for memory clients, DRAM chip-select/base/limit/mode/aperture fields, garlic isochronous/priority/credit controls, garlic write-priority controls, and a full-width clock-gating data port.
- `MC_GRUB_*`: probe map, post-probe delays, probe credits/timeouts, feature toggles, TX credit reserves, TCB indirect index controls, and TCB data low/high words.
- `MCIF_WB_*`: writeback buffer-manager software and VCE controls, current-line/status reporting, pitch, per-buffer status/status2 for buffers 1-4, arbitration, urgency watermarks, debug index/data, per-buffer Y/C base addresses and offsets, and hypervisor VMID default/allowed-mask controls.

Consumers use the macros either directly with bitwise operations or through AMDGPU register-field helpers such as `REG_SET_FIELD()` and `REG_GET_FIELD()`. Register address macros are not defined here; they come from the companion GMC 8.2 address/header files.

## Control Flow

There is no executable control flow in this chunk. Its operational flow is compile-time substitution:

1. A GMC 8.2 driver source includes the offset/address header and this `*_sh_mask.h` file.
2. Runtime driver code reads or constructs a 32-bit MMIO register value.
3. The driver combines a field value with this chunk's `__SHIFT` and `_MASK` constants, usually through shared helper macros.
4. The resulting value is written to hardware, or a read value is decoded for status, fault, debug, perf, or display writeback handling.

The file order is hardware-block oriented rather than executable. Repeated register families are intentionally parallel layouts across blocks, counter slots, VMIDs, contexts, virtual functions, DRAM channels, arbitration groups, or MCIF writeback buffers.

## State And Invariants

- This chunk defines no mutable C state; it encodes hardware register layout as preprocessor integer literals.
- Each visible field pair is a hardware ABI: the mask and shift must describe the same bit span in the same 32-bit register. A bad value compiles cleanly but misprograms or misdecodes hardware.
- Most fields are 32-bit register subfields. Full-word data/counter/address fields use `0xffffffff` with shift `0x0`; page number and offset fields often use 28-bit or 18-bit masks; many control/status bits are single-bit masks.
- Numbered families such as `ATC_VMID0_PASID_MAPPING` through `ATC_VMID15_PASID_MAPPING`, `VM_INVALIDATE_REQUEST/RESPONSE` domains 0-15, `MC_VM_FB_SIZE_OFFSET_VF0` through `_VF15`, and `MCIF_WB_BUF_1` through `_4` are separate hardware slots and should not be collapsed as duplicate definitions.
- The VM and ATC groups describe state that is live in GPU address translation: page-table depth/block sizing, TLB/cache invalidation, ATS outstanding state, PASID-to-VMID mapping, default page behavior, protection fault capture, and physical/logical page bases.
- The GMCON and MC_GRUB groups expose controls with sequencing implications: stutter/self-refresh gating, PGFSM access, RENG execution, probe credits/delays, priority updates, stalls, and TCB indexed data.
- The MCIF writeback groups expose buffer ownership and synchronization state: software/VCE lock bits, interrupt enable/ack/status, active/next buffer, field/new-content flags, current-line counters, overflow/line/frame errors, pitch, buffer addresses, and VMID filtering.

## Dependencies

- The rest of `gmc_8_2_sh_mask.h` provides the include guard, earlier register fields, and the register groups that precede this chunk. This chunk includes the closing guard line at 7850.
- The matching GMC 8.2 address definitions are required to bind these field layouts to actual MMIO registers, typically from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_2_d.h` or related generated GMC 8.2 headers.
- AMDGPU/SOC15 register helpers provide the typed usage pattern at runtime. These macros are conventionally consumed by `REG_SET_FIELD()`, `REG_GET_FIELD()`, raw mask/shift expressions, and MMIO read/write helpers.
- The bit layouts depend on AMD GMC 8.2 hardware specifications or generated register metadata that are not present in this chunk. Field names give clues but not full semantic contracts, enumerated values, reset values, or access permissions.
- Similar macro names appear in other ASIC headers such as `gmc_7_0_sh_mask.h` and later DCN/GMC mask headers. Those files are useful for comparison but are not authoritative for GMC 8.2 values.

## Risks

- Manual edits are high risk. This file is effectively generated hardware ABI data; changing a mask or shift can silently affect memory translation, fault handling, arbitration, power management, performance counters, or display writeback.
- The chunk starts mid-register. `MC_XBAR_ARB_MAX_BURST` cannot be fully validated from this range alone because the earlier read/write port masks and shifts are outside the chunk.
- Some names contain doubled `MASK` suffixes, such as `VM_FAULT_CLIENT_ID__MEMORY_CLIENT_MASK_MASK` and `MCIF_WB_HVVMID_CONTROL__MCIF_WB_ALLOWED_VMID_MASK_MASK`. These appear to be generated from fields whose hardware name includes `MASK`; normalization tools must not "fix" them.
- These untyped macros can be combined with the wrong register address without compiler errors. Register prefix discipline and matching offset headers are the only safeguards.
- Side-effect fields are not documented here. Examples include interrupt ack bits, cache/TLB invalidate controls, power/stutter overrides, PGFSM read/write controls, lock bits, fault-save/default enables, and stall/priority controls.
- Status and debug fields may have read-only, write-one-to-clear, latch, indexed, or privilege semantics that are invisible in this header. Downstream code must derive those rules from register docs or established driver paths.
- Address and size fields use hardware units such as logical/physical page numbers, TOM/MMIO encodings, framebuffer size/offset units, and buffer offsets. The macros do not document unit size, alignment, sign/zero extension, or valid ranges beyond bit width.

## Unresolved Cross-Chunk References

- Lines before 5196 are needed to complete `MC_XBAR_ARB_MAX_BURST` and to understand the immediately preceding crossbar arbitration fields.
- Register address macros and base-index macros are outside this chunk, so this report cannot map each field to an MMIO address.
- Valid field enumerations, reset values, write ordering, and access semantics are not visible and must come from generated enum/default headers, hardware register documentation, or downstream driver code.
- Runtime users are outside the chunk. Important consumers likely include GMC, VM/GFXHUB, power/stutter, performance counter, KFD/VMID/PASID, RAS/debug, and display writeback paths that include the GMC 8.2 generated headers.
- The file closes at line 7850, so there is no next chunk for this file after `MCIF_WB_HVVMID_CONTROL`; however, the semantic meaning of the final HVVMID fields still depends on external VMID and MCIF writeback programming code.
