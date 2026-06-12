# Chunk Research: chunk_379a7f44bbce_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 17786-20336

## Scope

This chunk is a generated AMD GC 12.0.0 register field mask header segment. It contains only preprocessor macros for register bit shifts and masks; there are no functions, structs, runtime branches, or C state transitions in this line range. The visible register coverage spans the tail of performance counter data registers, the `gc_gfx_cpwd_cpwd_perfsdec` performance selector block, GDFLL/XVMIN/GRTAVFS control blocks, several hypervisor-facing RLC/CP/GRBM blocks, and the start of the `gc_gfx_cpwd_cpwd_rlcdec` RLC block.

## APIs And Exports

The exported surface is a flat macro namespace. Each register field is represented as:

- `<REGISTER>__<FIELD>__SHIFT`, the bit offset used when packing or extracting the field.
- `<REGISTER>__<FIELD>_MASK`, the mask for the field in the 32-bit register value.

The initial lines continue full-width low/high performance counter value registers for `GC_EA_CPWD`, `GC_EA_SE`, `GL2C`, `GL2A`, `CHC`, `RLC`, `GCR`, and `CHA`. These use `PERFCOUNTER_LO` or `PERFCOUNTER_HI` at shift `0x0` with mask `0xFFFFFFFFL`.

The `gc_gfx_cpwd_cpwd_perfsdec` block defines performance event selection macros for command processor subblocks (`CPG`, `CPC`, `CPF`), graphics register bus management (`GRBM`), geometry engines (`GE1`, `GE2_DIST`), EA, GL2, CHC, GCR, CHA, and RLC. Common selector fields include 10-bit `PERF_SEL` lanes, secondary `PERF_SEL1/2/3` lanes, 4-bit counter or performance modes in the high nibble range, and SPM-related mode fields. It also exports latency/statistics selectors and draw-window registers such as `CP_DRAW_OBJECT`, `CP_DRAW_WINDOW_LO/HI`, and `CP_DRAW_WINDOW_CNTL`.

The RLC SPM portion exports ring, mux, accumulation, pause, status, request/return, and command-ack fields. Notable registers include `RLC_SPM_PERFMON_CNTL`, ring base/size/wrptr/rdptr, global and SE mux select address/data pairs, accumulation data/control/status/mode fields, RSPM request and return registers, and `RLC_SPM_RSPM_CMD_ACK` bits for `SE0` through `SE7` plus `SPM_ACK`.

The GDFLL/XVMIN/GRTAVFS sections export voltage/frequency control and proxy-access fields: hysteresis control/status, XVMIN write data, RTAVFS address/write/read/control/status fields, target frequency/voltage request fields, soft reset, PSM sampling, clock select, and `GFX_ICG_GRTAVFS_CTRL__DYN_OVERRIDE`.

The hypervisor-facing RLC and CP blocks export status, microcode, memory, instruction-cache, address-range, checksum, remapping, and virtual-function/physical-function selection masks. Examples include `RLC_SDMA*_STATUS`, RLC microcode/IRAM/DRAM/SRM address-data pairs, GL2/CH pipe steering maps, CP PFP/ME/MEC/MES microcode address/data/version fields, instruction-cache base/control/op-control fields, MES data/code bounds, and GRBM SR/index/remap control fields.

The `gc_gfx_cpwd_cpwd_rlcdec` block starts at line 19741 and exports RLC control/status, timers, interrupts, clock counting, doorbells, power gating, clock gating, CGCG/CGLS, dynamic/static per-WGP power gating, SERDES, general-purpose registers, and GPM interrupt controls. The requested range ends after `RLC_SRM_CNTL__RESERVED__SHIFT`; the corresponding `RLC_SRM_CNTL` masks and following SRM command/index fields are outside this chunk.

## Control Flow

There is no executable control flow in this chunk. The practical flow is imposed by consumers that include this header and use the shift/mask pairs to compose MMIO register values, decode readbacks, configure performance monitoring, upload or validate microcode, select per-engine counters, program power/clock gating behavior, and poll status/acknowledgement bits.

Several visible register groups imply driver-side sequences:

- Performance monitoring setup likely writes selector registers (`*_PERFCOUNTER*_SELECT*`), enables sampling via `CP_CP_PERFMON_CNTL`, `RLC_PERFMON_CNTL`, SPM mode/control registers, then reads low/high counter data from earlier value registers.
- RLC SPM accumulation likely uses mode/control strobes, ring base/size, mux select address/data, sample counts, thresholds, status bits, and command acknowledgements.
- GRTAVFS proxy access likely programs an address and write data, toggles `SET_WR_EN` or `SET_RD_EN`, then polls write-ack or read-data-valid status before consuming read data.
- CP/RLC microcode access likely uses address/data pairs and checksum/version registers, with `PIPE_SEL` fields selecting per-pipe views where provided.
- Clock and power management flows likely write RLC clock-count controls, power-gating controls, CGTT/MGCG overrides, CGCG/CGLS controls, delay thresholds, WGP masks, and doorbell controls, then read status/valid/busy fields.

## State

The file itself carries no mutable state. It defines symbolic constants for hardware state fields. The hardware state represented by this chunk includes:

- Performance counter configuration and counter readback state for CP, GRBM, GE, EA, GL2, CHC, RLC, GCR, and CHA blocks.
- RLC SPM ring buffer base/size/pointers, mux selection, accumulation data RAM/controller RAM, accumulation mode/status, pause/status FSM state, RSPM request/return data, and command acknowledgements.
- GDFLL/RTAVFS voltage-frequency request, target, reset, PSM, clock, and dynamic clock-gating override state.
- RLC hypervisor and RLCG state: SDMA status, semaphores, busy/clock gating controls, interrupt handler cookie state, microcode checksum, RLC GPM/LX6/SRM addressable memories, pipe steering, SA/GL2C disable maps, and RLCG doorbells.
- CP hypervisor state: context range, PFP/ME/MEC/MES microcode address/data/checksum/version registers, instruction-cache base/control/op-control registers, and MES/GFX/MEC code/data memory bounds.
- GRBM targeting/remap state for indexed save/restore or hypervisor access, including SE/SA/instance broadcast and remap fields.
- RLC runtime state in `rlcdec`: F32 enable/version, busy flags, active SE mask, timers, legacy and CP/RLC interrupts, GPU/reference clock counters, power-gating controls, thread priority/enable/reset/cache invalidation, SERDES busy/data, general-purpose scratch registers, and interrupt disable/force masks.

## Dependencies

This header segment depends on the rest of `gc_12_0_0_sh_mask.h` for adjacent register definitions and on companion AMD register offset headers for the actual register addresses. Consumers are expected to be AMDGPU kernel code that already has MMIO access helpers, register address macros, and bitfield helper conventions.

There are no local includes or external library calls in the chunk. The macros use C integer literals with an `L` suffix and assume 32-bit register values. Correct use depends on consumers pairing these masks with the matching register offsets from the same ASIC generation and using appropriate read/modify/write helpers for reserved fields.

## Risks And Edge Cases

- The chunk starts after `GC_EA_CPWD_PERFCOUNTER0_{LO,HI}` and begins at `GC_EA_CPWD_PERFCOUNTER1_LO`, so the complete counter-value family is split across chunks.
- The chunk ends mid-register at `RLC_SRM_CNTL`: only shifts are visible for `SRM_ENABLE`, `AUTO_INCR_ADDR`, `SRM_GPM_FIFO_RESET`, and `RESERVED`; their masks appear immediately after the requested range.
- Many registers contain reserved fields with explicit masks. Driver writes must preserve or intentionally set reserved bits according to hardware guidance; blind writes built only from visible non-reserved masks can still affect adjacent reserved bits if not read-modify-written.
- Repeated selector patterns are similar but not identical. For example `CPF_TC_PERF_COUNTER_WINDOW_SELECT__INDEX_MASK` is narrower than CPG/CPC equivalents, and some `*_SELECT1` registers order `PERF_MODE2/3` differently. Mechanical reuse across blocks can misprogram fields.
- Several low/high register pairs represent 64-bit values split across two 32-bit registers. Consumers need a hardware-correct latch/read ordering; the macros do not describe atomicity.
- Fields named `*_CLEAR`, `*_STROBE*`, `*_RESET*`, and `*_CAPTURE` likely have write-one or edge-trigger semantics. The masks alone do not encode side effects.
- Power/clock/voltage control fields (`RLC_PG_CNTL`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL`, GRTAVFS target fields) can affect hardware availability and timing. The header cannot express required sequencing, polling, or firmware ownership.
- Hypervisor and microcode address/data fields expose privileged control surfaces. Using the wrong `PIPE_SEL`, VMID, bounds, checksum, or cache invalidation sequence could corrupt CP/RLC firmware state.
- Widths vary substantially: 1-bit flags, 2-bit modes, 3-bit remaps, 4-bit modes, 8/10/16-bit selectors, 18-bit ranges, and full-width data fields all appear. Callers must shift before masking or use local field-prep helpers consistently.

## Unresolved Cross-Chunk References

- The preceding chunk contains earlier performance counter value registers, including `GE2_DIST_PERFCOUNTER*` and `GC_EA_CPWD_PERFCOUNTER0_{LO,HI}`, which complete the counter families started before line 17786.
- Register address macros for all names in this chunk are not in this `_sh_mask.h` segment; they should be resolved in the companion `gc_12_0_0_offset.h` or related generated offset headers.
- The mask half of `RLC_SRM_CNTL` and the following `RLC_SRM_GPM_COMMAND_STATUS` and SRM index-control registers continue after line 20336.
- Behavior for the performance monitor, RLC SPM, RTAVFS, RLCG doorbell, CP microcode, and power-gating programming sequences must be inferred from AMDGPU driver source and hardware documentation outside this chunk.
