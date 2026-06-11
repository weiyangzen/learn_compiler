## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`

**Purpose:**  
This generated-style AMDGPU DCN 3.1.4 register offset header maps symbolic register names to numeric offsets and base-index selectors. The visible chunk covers display/audio hardware blocks including Azalia/HDA audio controller, VGA legacy registers, DCCG clocking, DMU/DMCU/DMCUB control, interrupt routing, MMHUBBUB/writeback, and DC perfmon blocks.

**Important symbols/configuration:**  
- Header guard: `_dcn_3_1_4_OFFSET_HEADER`.
- `reg...` macros define MMIO-style register offsets plus paired `reg..._BASE_IDX` macros.
- `ix...` macros define indexed-register offsets, especially Azalia codec, endpoint, stream, VGA sequencer/CRTC/graphics/attribute, sink info, CRC, and audio descriptor indices.
- Base-index values visible are mainly `0`, `1`, and `2`, likely selecting register base arrays used by AMD register access macros.
- Repeated Azalia endpoint definitions exist for output endpoints `0..7`, input endpoints `0..7`, and streams `0..15`.
- DCCG symbols include pixel/stream/audio DTOs, PHY PLL pixel resync controls, DSC/DPP clock DTO controls, global timing counter registers, and clock-gating controls.
- DMU/DMCU/DMCUB symbols include power-gating domains, firmware RAM access, interrupt masks/status, mailbox/inbox/outbox registers, scratch registers, secure control, memory regions, and GPINT data registers.
- Interrupt routing symbols include many `*_INTERRUPT_DEST` macros for display sub-blocks such as DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC, OTG, DIG, HPD, AZ, AUX, DSC, and HPO.

**Dependencies:**  
This header has no C declarations, includes, types, functions, or runtime dependencies in the visible chunk. It depends structurally on consumers knowing how to combine these offsets and base indices with AMDGPU/DC register access helpers and bitfield headers. The MIT license and AMD copyright are included.

**Integration role:**  
The file is an ASIC-specific register map for DCN 3.1.4. Driver code can refer to stable symbolic names instead of raw numeric offsets when programming display clocks, audio endpoints, VGA compatibility paths, power management, interrupts, writeback buffers, and microcontroller/DMCUB interfaces. The paired `_BASE_IDX` macros are important because identical-looking offsets may belong to different register base spaces.

**Risks:**  
- Offset macros are hardware ABI: wrong values can cause invalid MMIO access, display/audio failure, firmware communication breakage, or hard-to-debug power/interrupt issues.
- Many aliases intentionally share the same offset, for example some Azalia CORB/RIRB fields and VGA indexed/data registers. Consumers must rely on the correct semantic symbol and bit definitions.
- The chunk is partial; later registers or closing `#endif` are not visible, so completeness cannot be verified here.
- Repetition across endpoints/streams creates copy-paste risk if manually edited. This should be treated as generated or source-of-truth-derived data.

**Study notes:**  
Read this as a register vocabulary, not executable logic. Start by grouping symbols by `// addressBlock` comments, then trace consumers that reference specific `reg*` or `ix*` names. Pay special attention to `_BASE_IDX`, because offset alone is insufficient to identify the final hardware address space. For audio work, focus on `AZALIA`, `AZF0STREAM*`, `AZF0ENDPOINT*`, and input endpoint blocks. For display clocking, focus on `DCCG`, `DTO`, `PIXCLK`, `SYMCLK`, `DPPCLK`, `DSCCLK`, and `DTBCLK` symbols. For firmware and DMCUB paths, focus on `DMCU_*`, `DMCUB_*`, inbox/outbox, scratch, interrupt, and memory-region registers.
