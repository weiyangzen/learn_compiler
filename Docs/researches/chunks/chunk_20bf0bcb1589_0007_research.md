# Chunk Research: chunk_20bf0bcb1589_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 14360-17026

## Scope

This chunk is a generated AMD DCN 3.1.4 register shift/mask header segment. It contains C preprocessor constants that describe bit offsets and bit masks for 32-bit hardware registers. There are no function bodies, structs, runtime branches, storage definitions, include directives, or conditional compilation blocks in the requested range.

The range starts in the middle of `DMCUB_INTERRUPT_STATUS`: line 14360 is already in the mask half of that register and earlier status shifts and first masks are outside the chunk. From there it covers the rest of the DMCUB interrupt/mailbox/control metadata, MCIF writeback buffer-manager fields, MMHUBBUB and VGAIF fields, HDA/Azalia windows and audio controller fields, DCHUBBUB SDPIF/return-path/arbitration/perfmon fields, and the beginning of DCN VM context page-table fields. It ends after `DCN_VM_CONTEXT10_PAGE_TABLE_BASE_ADDR_LO32`; the start/end address fields for context 10 and later contexts continue after the chunk.

## APIs And Data Contract

The public API is a set of generated preprocessor symbols consumed by AMDGPU/DC register-access code. For each visible hardware field, the header normally provides:

- `<REGISTER>__<FIELD>__SHIFT`: the low bit position of the field within the register.
- `<REGISTER>__<FIELD>_MASK`: the bit mask used to isolate or update that field.

Most full-width payload registers use shift `0x0` and mask `0xFFFFFFFFL`; narrower control/status fields use masks such as `0x00000001L`, `0x000000FFL`, `0x0000FFFFL`, or high-half masks like `0xFFFF0000L`. The constants are not self-sufficient: consumers must combine them with matching register address/offset definitions from companion DCN 3.1.4 headers and with AMD display register helper macros.

Major visible API families are:

- DMCUB control and messaging: tail of `DMCUB_INTERRUPT_STATUS`, full `DMCUB_INTERRUPT_TYPE`, extended interrupt status/context/ack, fault-address registers, secure reset/fault control, memory QoS control, inbox/outbox base/size/read/write pointers for mailboxes 0 and 1, timer trigger/current/window fields, scratch registers 0-15, `DMCUB_CNTL`, GPINT data in/out registers, low-speed wake interrupt enable, memory power control, processor id, soft reset, and GPINT data inputs 2-6.
- MCIF writeback and MMHUBBUB writeback: `MCIF_WB_*` buffer manager, buffer pitch/status/address/size/resolution, arbitration, clock/SCLK/P-state/self-refresh, VMID, minimum time-to-output, and watermark fields.
- MMHUBBUB core controls: warmup configuration/control/base/region/VMID, minimum TTO, top-level control, SMU watermark control, WBIF miscellaneous/outstanding counters, VGA source split, memory power status/control, clocking, soft reset, error status, and client unit id fields.
- VGAIF fields: `MCIF_CONTROL`, write-combine control, and phase outstanding counters.
- DC perfmon groups: `DC_PERFMON3_*`, `DC_PERFMON4_*`, and `DC_PERFMON5_*` counter control/state/monitor/value/interrupt fields for the visible MMHUBBUB, HDA, and DCHUBBUB perfmon address blocks.
- HDA/Azalia windows: stream index/data pairs for output streams 0-15, endpoint index/data pairs for endpoints 0-7, input endpoint index/data pairs for input endpoints 0-7, `AZ_CLOCK_CNTL`, Azalia controller clock/audio DTO/DMA/ring/CRC/memory power fields, codec root parameter/control fields, GTC group offsets, and display audio port connectivity fields.
- DCHUBBUB SDPIF/VM aperture fields: SDPIF config registers, physical VM request, force-IO status, framebuffer base/top/offset, AGP bottom/top/base, local HBM address start/end/lock control, and SDPIF memory power controls/status.
- DCHUBBUB return path and memory/CRC fields: return-path memory power, CRC control/results, DCC statistic controls/counters, compression buffer control, DET0-DET3 controls, memory power mode/status, compression-buffer memory power latencies, reserved-space fields, and debug control.
- DCHUBBUB arbitration and timing: outstanding request controls, saturation level, QoS force, DRAM state control, watermark sets A-D for urgent data, memory trip time, self-refresh entry/exit, Z8 entry/exit, DRAM clock change, fractional urgent bandwidth, host VM control, watermark change control, timeout enable, global timer, surface-check address pairs, VTG0-VTG3 controls, DCHUBBUB soft reset, DCHUBBUB/DCFCLK clock controls, vline snapshot, control/status, timeout detection/interrupts, frequency monitor, and test debug index/data.
- DCN VM context page tables: context 0 through context 9 are complete in this range, each with page-table depth/block-size control plus page-table base, start, and end address high/low fields. Context 10 starts at its control and base address high/low fields only.

## Control Flow

There is no executable control flow in this chunk. The only local ordering is the generated register-map order:

1. Finish the visible portion of DMCUB interrupt status and define the remaining DMCUB control, messaging, timer, scratch, GPINT, reset, and memory-power field metadata.
2. Enter the `dce_dc_mmhubbub_mcif_wb0_dispdec` address block and define writeback buffer manager fields for buffer state, addresses, sizes, arbitration, timing, VMID, and P-state interaction.
3. Define MMHUBBUB, VGAIF, HDA/Azalia, and DCHUBBUB address-block field metadata in the order generated from the ASIC register database.
4. Finish with the start of the `dce_dc_dchubbubl_hubbub_vmrq_if_dispdec` VM request interface, covering VM contexts 0-9 and the beginning of context 10.

Runtime control flow is entirely in consumers outside this file. Typical caller behavior is to select an ASIC-specific register list, use the companion address macro for a register, then use these `__SHIFT` and `_MASK` constants with helpers such as read-modify-write field updates, packed register writes, or masked reads.

Several field names imply runtime sequencing requirements that this header does not implement: interrupt ack/status handling, mailbox pointer updates, buffer lock and new-content handoff, writeback buffer switching, audio indirect-index writes, CRC one-shot completion polling, memory-power force/status polling, watermarks and P-state transitions, soft resets, clock gating, timeout detection, and VM context programming.

## State And Semantics

This chunk defines immutable compile-time register metadata. It does not allocate software state and does not access hardware by itself. The fields describe mutable state in several hardware units:

- DMCUB state includes firmware-facing interrupts, timer events, inbox/outbox rings, general-purpose interrupt payload registers, scratch registers, fault address reporting, secure/soft reset status, and local memory power/QoS controls.
- MCIF writeback state includes buffer manager enable/interrupt/lock controls, per-buffer active/locked/overflow/new-content/TMZ/status bits, luma/chroma pitch and addresses, buffer resolution and size, arbitration slice/time-per-pixel controls, watermark/P-state controls, VMID selection, and minimum TTO.
- MMHUBBUB and DCHUBBUB state covers display memory hub timing, warmup, return paths, compression buffer sizing and interrupts, DCC statistics, DET allocation, memory power modes and statuses, clock control, soft reset, and data fabric request behavior.
- HDA/Azalia state is mostly indirect-window plumbing: repeated `INDEX` and `DATA` register pairs select stream, endpoint, input-endpoint, or codec-root indexed registers. Controller fields also describe DTO phase/module, DMA snoop/isochronous settings, CRC controls/results, cyclic-buffer sync, output stream arbitration, and audio memory power.
- Perfmon state includes counter event selection, increment/run/stop modes, counter state readback, current-value interrupt status/ack bits, monitor run controls, and high/low value reads.
- VM state includes DCN VM framebuffer/AGP/local-HBM apertures and VM context page-table controls. Context fields pair 32-bit high/low page directory base values with start/end logical page number ranges; high start/end fields expose only the high 4 bits, while low fields are full-width.

The generated field names encode the intended grouping but not legal enum values. For example, `*_MODE`, `*_SEL`, `*_STATE`, `*_QOS`, `*_MEM_PWR_MODE`, page-table depth, and page-table block-size masks identify bit layout only. The allowed values and required update order must come from hardware documentation or the driver code using these macros.

## Dependencies And Consumers

This chunk depends on the broader AMD DCN register-header ecosystem:

- Companion DCN 3.1.4 offset/address headers provide register addresses for names such as `DMCUB_INTERRUPT_TYPE`, `MCIF_WB_BUFMGR_SW_CONTROL`, `AZALIA_CONTROLLER_CLOCK_GATING`, `DCHUBBUB_ARB_HOSTVM_CNTL`, and `DCN_VM_CONTEXT0_CNTL`.
- AMD display register helper macros/functions combine the address definitions with these masks and shifts for MMIO reads/writes and field updates.
- DCN 3.1.4 display code includes this header directly, including `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`.
- Hardware-specific generated register-list tables outside this chunk likely map these raw symbols into higher-level structs for DMCUB, Hubbub, writeback, audio, VM, interrupt, and perfmon programming.

No local include guard, license, generator metadata, or top-level macro aliases are visible in the requested lines. Those are cross-chunk context.

## Risks And Edge Cases

- The chunk boundaries split register groups. `DMCUB_INTERRUPT_STATUS` begins before line 14360, so this chunk only has the later status masks; context 10 VM page-table fields continue after line 17026.
- These are hardware ABI constants. A wrong shift or mask compiles cleanly but can corrupt unrelated hardware fields, mis-handle interrupts, point a mailbox at the wrong address, or program an invalid VM aperture.
- Many macros are generated and repetitive across buffers, endpoints, streams, watermarks, VTGs, perfmon instances, and VM contexts. Copy/paste fixes are risky because one instance number or suffix can be wrong while the bit pattern still looks plausible.
- High-bit masks use `L` constants such as `0x80000000L`, `0xE0000000L`, `0xF0000000L`, `0xFF000000L`, and `0xFFFF0000L`. Consumers should use unsigned register types or established helper macros to avoid signedness and sign-extension surprises in ad hoc arithmetic.
- Several fields are status/ack/clear pairs. Generic read-modify-write code must respect write-one-to-clear or write-ack semantics where applicable; this header does not encode access type.
- Indirect Azalia stream/endpoint/input endpoint windows reuse a small index/data pattern. The visible masks describe the window register layout, not the indexed register namespace behind it. Using the wrong index aperture can access the wrong logical audio register.
- Memory power, clock gating, soft reset, timeout, watermark, CRC, and VM page-table fields require sequencing and polling in driver code. The mask header gives no delay, readiness, or lock ordering rules.
- VM context fields are repeated with identical bit positions. A table-driven user must keep context number, address macro, and mask prefix aligned; mixing a context 7 address with context 8 masks would likely compile but be semantically wrong.

## Unresolved Cross-Chunk References

- The earlier part of `DMCUB_INTERRUPT_STATUS`, including its register comment, all shift macros, and first masks through `DMCUB_INBOX1_READY_INT_STAT_MASK`, is in the previous chunk.
- The DMCUB interrupt enable and ack groups immediately preceding the visible status tail are outside this range.
- `DCN_VM_CONTEXT10_PAGE_TABLE_START_ADDR_*`, `DCN_VM_CONTEXT10_PAGE_TABLE_END_ADDR_*`, and contexts after 10 continue after line 17026.
- Matching register offset/address definitions for every field family are outside this shift/mask header chunk.
- Legal enum values, reset values, access permissions, side effects, and required programming sequences are not represented here and must be resolved from adjacent generated headers, consumer driver code, or hardware documentation.
