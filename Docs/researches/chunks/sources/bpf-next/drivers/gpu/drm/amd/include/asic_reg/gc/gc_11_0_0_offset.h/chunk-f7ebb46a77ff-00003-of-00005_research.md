## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 11.0.0. It contains C preprocessor macros mapping hardware register symbolic names to numeric MMIO/register offsets, plus companion `*_BASE_IDX` macros. The visible portion is data-only: no functions, types, includes, conditionals, or executable logic.

Purpose: provide stable symbolic register names for AMDGPU driver code and related register programming paths. Consumers can use names like `regDB_RENDER_CONTROL`, `regPA_SC_RASTER_CONFIG`, `regCP_DMA_ME_COMMAND`, or `regSPI_CONFIG_CNTL` instead of hard-coded offsets.

Important visible structure:
- Each register generally appears as:
  - `#define regNAME 0x....`
  - `#define regNAME_BASE_IDX 1`
- Address block comments group offsets by hardware decoder/block and list a base address, for example:
  - `gc_gfxdec0`, base `0x28000`
  - `gc_pfvf_cpdec`, base `0x2a000`
  - `gc_pfonly_cpdec`, base `0x2e000`
  - `gc_gfxudec`, base `0x30000`
  - `gc_cprs64dec`, base `0x32000`
- The macro values are relative-looking register indices within the ASIC register namespace, not full byte addresses in this file.

Major register families visible:
- `GUS_*`: scheduling/priority, DRAM/IO arbitration, SDP credits/reserves, L1 channel/subarray counters, misc/error/status controls.
- `DB_*`: depth buffer render control, depth/stencil clear/base/info/control, occlusion counts.
- `PA_*`: primitive/rasterization/scissor/viewport/clip/VRS/conservative rasterization state.
- `CB_*`: color buffer target masks, blend controls, color target base/view/info/attrib/DCC registers for MRT slots 0-7.
- `SPI_*`, `SQ_*`, `SQC_*`: shader processor/input interpolation, scratch, debug, runtime/shader memory configuration, resource reservation.
- `CP_*`: command processor DMA, indirect buffers, fences, append/atomic/preop registers, counters, MES control.
- `VGT_*`, `GE_*`: vertex/geometry/tessellation/draw setup and counters.
- `GDS_*`: global data share reads/writes/atomics, ordered append, streamout counters.
- `DIDT_*`, `GC_CAC_*`, `SE_CAC_*`, `EDC_*`, `PCC_*`, `PWRBRK_*`: power, activity, throttling, energy/current or clock-related control/status/weight registers.

Notable aliasing:
- Some distinct macro names intentionally share the same offset, likely for semantic aliases or generation compatibility:
  - `regCP_PIPEID` and `regCP_RINGID` both `0x00d9`
  - `regCP_HPD_MES_ROQ_OFFSETS` and `regCP_HPD_ROQ_OFFSETS` both `0x1821`
  - `regSCRATCH_REG_ATOMIC` and `regSCRATCH_REG_CMPSWAP_ATOMIC` both `0x2048`
  - Several `CP_APPEND_*`, `CP_ATOMIC_*`, and `CP_ME_*` names share offsets.
  - `regCP_MES_INTR_ROUTINE_START` / `regCP_MES_MTVEC_LO` and corresponding `_HI` aliases share offsets.

Dependencies and integration role:
- This header depends only on the C preprocessor.
- It is likely included by AMDGPU GC 11.0.0 driver implementation and paired with related shift/mask headers for bitfield definitions, though those files are not visible here.
- The `_BASE_IDX` values are part of the AMD register access convention; visible entries all use base index `1`.
- The address block comments are important for tooling or humans correlating macro offsets with hardware blocks.

Risks:
- Register offsets are ABI/hardware-contract data. Any incorrect value can cause writes to the wrong hardware register.
- Aliased offsets are easy to misread as duplicates or copy-paste mistakes; automated cleanup could break meaningful names.
- This chunk starts mid-file and ends mid-definition (`regCP_MES_INTERRUPT_BASE_IDX` is cut off), so completeness cannot be verified from the provided text.
- The file contains only offsets, not field masks or access rules; using these names safely requires separate knowledge of register semantics and allowed access paths.
- PF/VF/PF-only block names imply virtualization-sensitive register regions. Code using these macros must respect access restrictions elsewhere.

Study notes:
- Read this as a register map, not normal handwritten logic.
- Preserve exact macro names, hex values, and aliases when modifying or regenerating.
- When tracing driver behavior, search for individual `reg...` names in call sites and pair them with bitfield headers before interpreting values.
- The base-address comments help segment the huge namespace into GPU functional blocks: render/depth/color, shader, command processor, GDS, power/throttle, and MES.
