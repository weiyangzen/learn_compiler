# Chunk Research: chunk_5e396f15e008_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`
Line range: 1-2490

## Scope

This chunk is the opening slice of a generated AMD GC 12.0.0 register offset header. It contains the MIT-style AMD copyright/license block, the file include guard `_gc_12_0_0_OFFSET_HEADER`, address-block comments, and 2,393 visible `#define` lines. The range has no functions, structs, enums, executable statements, inline control flow, or include directives.

The visible API is a list of register offset macros and companion `*_BASE_IDX` macros. The register offset values are internal offsets used by AMDGPU SOC15 register access helpers; the base index selects which GC base-address slot in `adev->reg_offset` should be combined with that offset. This chunk starts at the beginning of the file with `regSDMA0_DEC_START` and ends in the middle of the `gc_gfx_cpwd_cpwd_pfonly_gccacdec` block at `regPWRBRK_STALL_PATTERN_3_4`, so the final block continues in the next chunk.

## Address Blocks Covered

The chunk covers these generated address-block sections:

- Lines 28-935: `gc_gfx_cpwd_sdma0_sdmadec`, base address `0x4980`, SDMA0 decoder/global registers and queue 0 through queue 7 register banks.
- Lines 936-961: `gc_gfx_cpwd_sdma0_sdmahypdec`, base address `0x3e200`, SDMA0 virtualization/hypervisor context and instruction-cache controls.
- Lines 962-967: `gc_gfx_cpwd_sdma0_sdmapspdec`, base address `0x3f200`, SDMA0 PSP reset-address offset.
- Lines 968-987: `gc_gfx_cpwd_sdma0_sdmaperfsdec`, base address `0x37880`, SDMA0 performance counter config/select registers.
- Lines 988-1003: `gc_gfx_cpwd_sdma0_sdmaperfddec`, base address `0x35980`, SDMA0 performance counter result registers.
- Lines 1004-1009: `gc_gfx_cpwd_sdma0_sdmapwrdec`, base address `0x3c430`, SDMA0 clock-gating control.
- Lines 1010-1917: `gc_gfx_cpwd_sdma0_sdmadec:1`, base address `0x6180`, SDMA1 counterpart of the SDMA decoder/global/queue banks.
- Lines 1918-1943: `gc_gfx_cpwd_sdma0_sdmahypdec:1`, base address `0x3e280`, SDMA1 virtualization/hypervisor controls.
- Lines 1944-1949: `gc_gfx_cpwd_sdma0_sdmapspdec:1`, base address `0x3f340`, SDMA1 PSP reset-address offset.
- Lines 1950-1969: `gc_gfx_cpwd_sdma0_sdmaperfsdec:1`, base address `0x378b0`, SDMA1 performance counter config/select registers.
- Lines 1970-1985: `gc_gfx_cpwd_sdma0_sdmaperfddec:1`, base address `0x359b0`, SDMA1 performance counter result registers.
- Lines 1986-1991: `gc_gfx_cpwd_sdma0_sdmapwrdec:1`, base address `0x3c434`, SDMA1 clock-gating control.
- Lines 1992-2081: `gc_gfx_cpwd_cpwd_grbmdec`, base address `0x8000`, GRBM status, soft reset, trap, error, scratch, and interface registers.
- Lines 2082-2203: `gc_gfx_cpwd_cpwd_cpdec`, base address `0x8200`, CP/CPC/CPF status, debug, busy/stall, ring pointer, queue threshold, and violation-address registers.
- Lines 2204-2239: `gc_gfx_cpwd_cpwd_padec`, base address `0x8800`, PA/VGT/GE/WD/IA UTCL1 status and pipeline control registers.
- Lines 2240-2403: `gc_gfx_cpwd_cpwd_shdec`, base address `0xb000`, compute dispatch, program, resource, VMID, static thread-management, user-data, tunnel/end, and SH reserved registers.
- Lines 2404-2409: `gc_gfx_cpwd_cpwd_rasdec`, base address `0xce00`, a RAS GE signature register.
- Lines 2410-2490: start of `gc_gfx_cpwd_cpwd_pfonly_gccacdec`, base address `0x2eb40`, GC CAC/EDC/throttle/stall-pattern registers. This block continues after the chunk.

## APIs And Data Contract

The exported API is purely preprocessor-based. Each register name has this shape:

- `regNAME`: a numeric register offset, such as `regSDMA0_CNTL 0x000d`, `regGRBM_STATUS 0x0da4`, `regCP_CPC_STATUS 0x0e24`, or `regCOMPUTE_PGM_RSRC1 0x1bb2`.
- `regNAME_BASE_IDX`: the base-address table index to use with the offset, commonly `0` for the main GC aperture and `1` for the higher SDMA hypervisor/perf/power and GC CAC regions.

Consumers pass these tokens to AMDGPU register helpers, including `SOC15_REG_ENTRY`, `SOC15_REG_ENTRY_STR`, `RREG32_SOC15`, `WREG32_SOC15`, and in SDMA code to helper functions that add an instance offset before using `RREG32`/`WREG32`. The matching `gc_12_0_0_sh_mask.h` header supplies bitfield masks and shifts; this file only says where the register is, not what each bit means.

The SDMA queue register banks are generated as repeated fixed-layout groups. For each queue, the visible contract includes ring-buffer control/base/read/write pointer registers, indirect-buffer registers, doorbell registers, CSA address registers, scheduling/preemption/context status, mid-command state, MQD base/control, dequeue request, and context status. This regular naming is important because SDMA code can use a queue number or instance number to choose related registers.

Some macros are aliases to the same offset. For example, in the CP block `regCP_RB0_RPTR` and `regCP_RB_RPTR` both map to `0x0f60`. In the compute block, destination-enable and static-thread-management names for shader engines share offsets such as `regCOMPUTE_DESTINATION_EN_SE0` and `regCOMPUTE_STATIC_THREAD_MGMT_SE0` at `0x1bb6`. These aliases encode hardware naming compatibility rather than duplicate storage.

## Control Flow

There is no local runtime control flow. Runtime behavior emerges when driver code includes this header and uses the macros in register access paths:

1. The consumer selects a hardware IP block, instance, and register token.
2. SOC15 or SDMA-specific helpers combine `adev->reg_offset[GC_HWIP][...][BASE_IDX]` with the `reg*` offset, sometimes adding an SDMA instance delta.
3. The driver reads, writes, or read-modify-writes the resulting MMIO address.
4. Hardware state changes in SDMA, GRBM, CP, PA/GE, shader/compute dispatch, RAS, or GC power/throttle blocks.

`sdma_v7_0.c` shows one concrete pattern: it includes this header, defines `SDMA1_REG_OFFSET 0x600`, and routes hypervisor-decoder offsets through base index `1` while normal SDMA offsets use base index `0`; `sdma_v7_0_get_reg_offset()` then adds the SDMA1 offset for instance 1. `gfx_v12_0.c` shows another pattern: GRBM and CP status macros from this chunk are used in debug register lists and idle polling through `RREG32_SOC15(GC, 0, regGRBM_STATUS)`.

## State And Semantics

The state described here is hardware register address state, not C storage. The macros identify MMIO locations for:

- SDMA engine control, firmware revision, power/cache/chicken bits, timestamps, watchdogs, queue reset/status, UTCL1 invalidation/XNACK/status, invalid address logging, scratch RAM, interrupts, context switching, MQD state, ring pointers, IB state, doorbells, and AQL/context status.
- SDMA virtualization and microcontroller-related state, including VM context bounds, active function ID, virtual reset, VM control, MCU control, and instruction-cache base/op/control.
- SDMA performance and power state, including counter config/select/result registers and SDMA clock gating controls.
- GRBM global graphics status, per-SE status, soft reset, clock gating, read/write error state, trap registers, scratch registers, and UTCL2 invalidation range.
- CP/CPC/CPF command processor status/debug/busy/stall state, command/data windows, ring read pointer aliases, queue thresholds, and privilege violation addresses.
- PA/GE/VGT/WD/IA pipeline and UTCL1 status/control state.
- Compute dispatch state, including dispatch dimensions, starts/restarts, thread counts, program GPU address, dispatch packet/scratch addresses, resources, VMID, static thread management, user data registers, dispatch tunnel/end, and wave restore/relaunch controls.
- RAS signature and the beginning of GC CAC/EDC/throttle/stall-pattern state.

The `*_BASE_IDX` values are part of the state contract because they determine the MMIO aperture used for a register. A numerically correct offset with the wrong base index can target the wrong physical address.

## Dependencies

This chunk depends on AMDGPU's generated-register naming conventions and SOC15 register access infrastructure. Visible consumers in this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, which includes this header and uses GRBM/CP/compute-facing macros in register lists and idle/status reads.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_0.c` and `sdma_v7_1.c`, which include this header for SDMA status/control/queue register offsets.
- SoC support files such as `soc24.c`, which place macros like `regGRBM_STATUS` and `regCP_CPC_STATUS` into register dump/reset tables.
- The paired `gc_12_0_0_sh_mask.h` header, needed whenever consumers manipulate bitfields rather than whole registers.
- Firmware, queue, IRQ, and ring-management code that uses the SDMA and CP registers named here, even though the sequencing logic is outside this header.

The register values appear generated from an external ASIC register specification. That generator and hardware specification are not present in this chunk, so semantic authority for register access permissions, reset values, side effects, and reserved address holes is external.

## Risks And Edge Cases

- Generated offset headers are brittle: a one-value edit can silently redirect MMIO reads or writes. There are no compile-time assertions in this chunk proving offsets or base indices against hardware tables.
- The `regSDMA1_*` decoder block mostly mirrors `regSDMA0_*` with a `0x600` offset. Consumer code also adds instance deltas in SDMA helpers, so code must not double-apply an instance offset when using already-instanced macros.
- Base index `0` versus `1` is easy to misuse. SDMA hypervisor/perf/power and GC CAC registers in this chunk use base index `1`, while many regular GC/SDMA/GRBM/CP/compute registers use base index `0`.
- Several register names are aliases for the same offset. This is useful for compatibility, but consumers must understand whether two names denote the same physical register before assuming independent state.
- The header does not encode access type. Status, read-only, write-one-to-clear, self-clearing, reset, power, throttle, and trap registers all look like simple offsets here.
- The header does not encode sequencing requirements. SDMA queue reset/preemption, GRBM soft reset, CP ring state, compute dispatch programming, and GC EDC/throttle controls likely require ordering and polling rules in consumer code.
- The chunk cutoff leaves `regPWRBRK_STALL_PATTERN_3_4` without its companion `regPWRBRK_STALL_PATTERN_3_4_BASE_IDX` inside this range, so a chunk-local consumer list would be incomplete at the boundary.

## Unresolved Cross-Chunk References

- The next chunk is required for the rest of `gc_gfx_cpwd_cpwd_pfonly_gccacdec`, starting with `regPWRBRK_STALL_PATTERN_3_4_BASE_IDX` at line 2491 and continuing through later PWRBRK/DIDT/CAC/power-related registers.
- Later chunks are needed for the remainder of the full 11,061-line header, including additional GCVM, CP queue, shader, graphics, texture, cache, and other GC 12.0.0 address blocks not visible here.
- The paired shift/mask header is needed to interpret fields within the registers named here. This chunk alone cannot determine bit positions, masks, default values, or legal values.
- Consumer sequencing lives outside the chunk. Correct runtime order for SDMA enable/reset/trap, CP/GRBM idle polling, compute dispatch programming, and GC power/throttle programming must be researched in the driver C files.
- The generated source specification is not visible. Any reconciliation of suspicious aliases, gaps, or base-index choices requires the generator output contract or AMD hardware register database.
