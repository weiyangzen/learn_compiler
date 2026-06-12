# Chunk Research: chunk_82723f9523fa_0009

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 19709-22073

## Scope

This chunk is part of a generated AMD GC 9.4.2 shader/register mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, branches, loops, or runtime side effects are defined in this line range.

The exported API pattern is consistent throughout the chunk:

- `REGISTER__FIELD__SHIFT` gives the field bit offset.
- `REGISTER__FIELD_MASK` gives the field bit mask.

Consumers pair these masks with the matching register address definitions from the GC 9.4.2 offset header and with driver bitfield helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_*`, and `WREG32_*`.

## Register Groups and API Surface

### Clock-Gating and Clock-Control Fields, Lines 19709-20328

The chunk starts mid-register in `CGTT_SX_CLK_CTRL4`; the comment and the first shift definitions are before this line range. The visible fields complete SX clock-control masks and then define a broad set of CGTT/SCLK control registers:

- `TD_CGTT_CTRL`, `TA_CGTT_CTRL`, `CGTT_TCI_CLK_CTRL`, `CGTT_GDS_CLK_CTRL`, `CGTT_TCP_TCR_CLK_CTRL`, and `CGTT_TCI_TCR_CLK_CTRL` use the common pattern of `ON_DELAY`, `OFF_HYSTERESIS`, optional `SPARE` or `RESERVED`, `SOFT_STALL_OVERRIDE[7:0]`, and `SOFT_OVERRIDE[7:0]`.
- `TCX_CGTT_SCLK_CTRL`, `TCC_CGTT_SCLK_CTRL`, `TCC_CGTT_SCLK_CTRL2`, `TCC_CGTT_SCLK_CTRL3`, and `TCA_CGTT_SCLK_CTRL` expose smaller SCLK override subsets and hysteresis fields for texture/cache blocks.
- `DB_CGTT_CLK_CTRL_0`, `CB_CGTT_SCLK_CTRL`, `CGTT_CP_CLK_CTRL`, `CGTT_CPF_CLK_CTRL`, `CGTT_CPC_CLK_CTRL`, `CGTT_RLC_CLK_CTRL`, and `GRBM_CGTT_CLK_CNTL` cover depth/color/command/RLC/GRBM clock control.
- `CGTT_CP_CLK_CTRL`, `CGTT_CPF_CLK_CTRL`, and `CGTT_CPC_CLK_CTRL` include `MGLS_OVERRIDE` plus `SOFT_OVERRIDE_PERFMON`, `SOFT_OVERRIDE_DYN`, and `SOFT_OVERRIDE_REG`.
- `RLC_GFX_RM_CNTL` exposes `RLC_GFX_RM_VALID` plus a wide reserved field.
- `SE_CAC_CGTT_CLK_CTRL` and `GC_CAC_CGTT_CLK_CTRL` expose CAC-related dynamic/register override bits.

These definitions are low-level power/clocking contracts. They are not self-describing about required sequencing, so runtime call sites must know whether a bit can be changed live or only during reset, suspend, or bring-up paths.

### Render Backend and Depth/Stencil Registers, Lines 20330-20717

The `gc_rbdec` address block begins at line 20330 and covers depth backend, color/render-backend redundancy, and backend-disable controls.

Depth backend debug and behavior registers include:

- `DB_DEBUG`, `DB_DEBUG2`, `DB_DEBUG3`, and `DB_DEBUG4`, with fields for disabling or forcing compression, HiZ/HiS, fast Z/stencil, surface sync, viewport behavior, EQAA behavior, forwarding/write-combine paths, process reset, context suspend handling, over-rasterization fixes, tile-cache eviction, and many other debug or workaround bits.
- `DB_CREDIT_LIMIT`, `DB_WATERMARKS`, `DB_FREE_CACHELINES`, `DB_FIFO_DEPTH1`, and `DB_FIFO_DEPTH2`, which describe credits, cacheline depths, FIFO depths, flush thresholds, and auto-flush controls.
- `DB_SUBTILE_CONTROL`, which maps MSAA sample-count-specific subtile dimensions for 1x, 2x, 4x, 8x, and 16x modes.
- `DB_EXCEPTION_CONTROL`, `DB_RING_CONTROL`, `DB_MEM_ARB_WATERMARKS`, and `DB_RMI_CACHE_POLICY`, covering panic-disable bits, counter control, memory-arbiter watermark fields, and cache policy bits for Z/S/HTILE/CC/FMASK/CMASK/DCC reads and writes.
- `DB_DFSM_CONFIG`, `DB_DFSM_WATERMARK`, `DB_DFSM_TILES_IN_FLIGHT`, `DB_DFSM_PRIMS_IN_FLIGHT`, `DB_DFSM_WATCHDOG`, `DB_DFSM_FLUSH_ENABLE`, and `DB_DFSM_FLUSH_AUX_EVENT`, which expose the DB DFSM bypass/flush/watermark/watchdog/event controls.

Render-backend topology and enablement fields include:

- `CC_RB_REDUNDANCY` and `GC_USER_RB_REDUNDANCY`, each with failed-RB and redundancy-enable fields for two RB groups.
- `CC_RB_BACKEND_DISABLE` and `GC_USER_RB_BACKEND_DISABLE`, each exposing an 8-bit backend-disable mask.

### Graphics Backend Addressing and Tiling, Lines 20718-21290

This section defines the GPU backend address configuration and tiling layout constants:

- `GB_ADDR_CONFIG` and `GB_ADDR_CONFIG_READ` expose topology fields such as `NUM_PIPES`, `PIPE_INTERLEAVE_SIZE`, `MAX_COMPRESSED_FRAGS`, `BANK_INTERLEAVE_SIZE`, `NUM_BANKS`, `SHADER_ENGINE_TILE_SIZE`, `NUM_SHADER_ENGINES`, `NUM_GPUS`, `MULTI_GPU_TILE_SIZE`, `NUM_RB_PER_SE`, `ROW_SIZE`, `NUM_LOWER_PIPES`, and `SE_ENABLE`.
- `GB_BACKEND_MAP`, `GB_GPU_ID`, and `CC_RB_DAISY_CHAIN` expose backend routing, GPU ID, and per-RB daisy-chain nibbles.
- `GB_TILE_MODE0` through `GB_TILE_MODE31` repeat the same field layout: `ARRAY_MODE`, `PIPE_CONFIG`, `TILE_SPLIT`, `MICRO_TILE_MODE_NEW`, and `SAMPLE_SPLIT`.
- `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15` repeat `BANK_WIDTH`, `BANK_HEIGHT`, `MACRO_TILE_ASPECT`, and `NUM_BANKS`.

These macros form a compact generated table schema. Consumers may calculate register names or offsets by index in nearby offset headers, but this chunk itself exposes each indexed mode as separate preprocessor names.

### Color Backend Control and Arbitration, Lines 21291-21487

The color backend block defines cache, blend, FIFO, memory-arbiter, and DCC controls:

- `CB_HW_CONTROL` contains cache eviction-point fields for CM/FC/CC plus many boolean optimization, blend, resolve, conflict-priority, serializer, and pixel-quad behavior controls.
- `CB_HW_CONTROL_1`, `CB_HW_CONTROL_2`, and `CB_HW_CONTROL_3` expose cache tag counts, FIFO depths, RMI credits, assumed depths, chicken bits, early write ack/nack controls, prefetch counts, clock-gating disables, bug-workaround disables, and RMI forcing bits.
- `CB_HW_MEM_ARBITER_RD` and `CB_HW_MEM_ARBITER_WR` share a weighted arbiter layout for read/write modes, urgent-age handling, age-breaking, per-client weights, decay, scaling, and grouped-last handling.
- `CB_DCC_CONFIG` covers DCC overwrite combiner depth/disable fields, constant encode disable, read-return skid FIFO depth, DCC cache eviction point, and DCC cache tag count.
- User-visible RB redundancy/backend-disable mirrors appear as `GC_USER_RB_REDUNDANCY` and `GC_USER_RB_BACKEND_DISABLE`.

### RLC Control, Timers, Power, and SERDES, Lines 21490-22073

The `gc_rlcpdec` address block begins at line 21490. It defines RLC control/status, safe-mode handshakes, GPM timers, load-balancing, power-gating, clock counters, and SERDES access fields.

RLC core and safe-mode fields include:

- `RLC_CNTL`, with enable, retry, read-cache-disable, and step bits.
- `RLC_STAT`, with RLC/SRM/GPM/SPM/MC busy bits and thread busy bits.
- `RLC_SAFE_MODE` and `RLC_RLCV_SAFE_MODE`, each exposing `CMD`, `MESSAGE`, `RESPONSE`, and reserved fields.
- `RLC_RLCV_COMMAND`, `RLC_UCODE_CNTL`, `RLC_GPM_THREAD_RESET`, `RLC_GPM_THREAD_PRIORITY`, and `RLC_GPM_THREAD_ENABLE`.

Timer, timestamp, and counter fields include:

- `RLC_REFCLOCK_TIMESTAMP_LSB/MSB`, `RLC_GPM_TIMER_INT_0` through `_3`, `RLC_GPM_TIMER_CTRL`, `RLC_GPM_TIMER_STAT`, `RLC_LB_CNTR_MAX`, `RLC_LB_CNTR_INIT`, `RLC_LOAD_BALANCE_CNTR`, `RLC_GPU_CLOCK_COUNT_LSB/MSB`, `RLC_CAPTURE_GPU_CLOCK_COUNT`, `RLC_CLK_COUNT_GFXCLK_LSB/MSB`, `RLC_CLK_COUNT_REFCLK_LSB/MSB`, `RLC_CLK_COUNT_CTRL`, `RLC_CLK_COUNT_STAT`, `RLC_GPU_CLOCK_32_RES_SEL`, and `RLC_GPU_CLOCK_32`.

Power, clock-gating, and load-balance fields include:

- `RLC_MEM_SLP_CNTL`, `RLC_LB_CNTL`, `RLC_MGCG_CTRL`, `RLC_PG_DELAY_2`, `RLC_GPM_STAT`, `RLC_PG_CNTL`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL`, `RLC_CGCG_RAMP_CTRL`, `RLC_DYN_PG_STATUS`, `RLC_DYN_PG_REQUEST`, `RLC_PG_DELAY`, `RLC_CU_STATUS`, `RLC_LB_INIT_CU_MASK`, `RLC_LB_ALWAYS_ACTIVE_CU_MASK`, `RLC_LB_PARAMS`, `RLC_THREAD1_DELAY`, `RLC_PG_ALWAYS_ON_CU_MASK`, `RLC_MAX_PG_CU`, and `RLC_AUTO_PG_CTRL`.

SERDES and master-mask fields include:

- `RLC_SERDES_WR_NONCU_MASTER_MASK_1` and `RLC_SERDES_NONCU_MASTER_BUSY_1`, covering second-bank SE/GC/TC/EA/spare master masks and busy bits.
- `RLC_SERDES_RD_PENDING`, `RLC_SERDES_RD_MASTER_INDEX`, `RLC_SERDES_RD_DATA_0/1/2`, `RLC_SERDES_WR_CU_MASTER_MASK`, and `RLC_SERDES_WR_NONCU_MASTER_MASK`.
- `RLC_SERDES_WR_CTRL` starts at line 22063 and is incomplete in this chunk. Visible shift fields cover `BPM_ADDR`, power down/up, P1/P2 selection, write/read command, read-data reset, short format, and `BPM_DATA`; later shift fields and all masks continue after line 22073.

## Control Flow

There is no executable C control flow in this chunk. The practical control flow is external:

1. Driver code includes this generated header.
2. Register-address macros from the matching offset header identify MMIO locations.
3. Runtime paths read, construct, modify, or poll register values using these `SHIFT` and `MASK` constants.

The most visible sequencing dependencies are implied by register families rather than expressed in code here: RLC safe-mode commands require polling response/status bits, clock-gating changes require hardware-safe timing, backend-disable/topology fields must align with discovered hardware configuration, and SERDES command bits require paired control/data/busy handling.

## State

The chunk describes hardware state rather than software-owned memory state.

- Clock/power state: CGTT, SCLK, MGCG, CGCG, CGLS, power-gating, memory sleep, load-balance, and always-active CU masks.
- Debug/workaround state: DB/CB debug bits, chicken bits, bug-workaround toggles, reset/process controls, and optimization disables.
- Topology/configuration state: GB address configuration, backend map, daisy chain, tile modes, macrotile modes, RB redundancy, backend-disable masks, and GPU ID.
- Flow-control state: credits, watermarks, cacheline/FIFO depths, memory arbiter weights, DFSM watermarks, watchdogs, and flush-event selectors.
- Status/observation state: RLC busy/status bits, GPM status, timer status, clock-counter valid bits, SERDES busy/pending bits, power-gating status masks, and work-pending CU masks.
- Command/window state: safe-mode command/response fields, SERDES read/write control/data/index fields, jump-table restore address, and ucode flags.

## Dependencies

- This header depends on the C preprocessor and the outer include guard and generated-file context defined outside this chunk.
- It is paired with GC 9.4.2 register address macros, typically from `gc_9_4_2_offset.h`; this file only supplies shifts and masks.
- Runtime use depends on AMDGPU register helper macros and SOC15 register access wrappers used elsewhere in the driver tree.
- The semantic correctness of many fields depends on hardware documentation or generated ASIC register databases; the macro names alone do not encode access type, reset value, write-one-to-clear behavior, read-only status, or required sequencing.
- Similar RLC safe-mode and tile-mode macro patterns are used by other AMD GPU generations in the repository, but this chunk is the GC 9.4.2-specific bit layout contract.

## Risks

- This is generated hardware contract data. Manual edits can compile cleanly while corrupting register programming, polling, or power sequencing.
- Many masks use the high bit and the `L` suffix, such as `0x80000000L` and `0xFFFFFFFFL`; consumers should preserve unsigned 32-bit register handling to avoid signedness surprises.
- Clock-gating, power-gating, reset, SERDES, backend-disable, and debug/workaround fields can affect GPU liveness. Incorrect writes may hang a block, hide a backend, break tiling, disturb RLC firmware, or make power-management state transitions unreliable.
- Repeated indexed families such as `GB_TILE_MODE0..31` and `GB_MACROTILE_MODE0..15` are easy to treat as interchangeable, but actual mode index usage is controlled by matching register offsets and hardware tables outside this chunk.
- Reserved and spare fields are exposed as masks. Call sites must avoid writing arbitrary values into them unless hardware documentation or generated init tables explicitly require it.
- Chunk boundaries split two register definitions. A parser or reviewer using only this chunk will see an incomplete `CGTT_SX_CLK_CTRL4` at the start and an incomplete `RLC_SERDES_WR_CTRL` at the end.

## Unresolved Cross-Chunk References

- `CGTT_SX_CLK_CTRL4` begins before line 19709; its comment, `ON_DELAY`, `OFF_HYSTERESIS`, `RESERVED`, `SOFT_STALL_OVERRIDE[7:0]`, and `SOFT_OVERRIDE6/5` shift definitions are outside this chunk.
- `RLC_SERDES_WR_CTRL` continues after line 22073 with `SRBM_OVERRIDE`, `RSVD_BPM_ADDR`, `REG_ADDR`, and all mask definitions.
- Later `RLC_SERDES_WR_DATA`, `RLC_SERDES_CU_MASTER_BUSY`, and `RLC_SERDES_NONCU_MASTER_BUSY` definitions follow after this range and are needed to complete the visible SERDES access family.
- The matching register offsets, include guard, file-level generation metadata, and any macro consumers are outside this chunk.
- Correct runtime interpretation of debug, power, clock, tiling, and SERDES fields depends on driver call sites and hardware sequencing documentation not present in this generated mask header.
