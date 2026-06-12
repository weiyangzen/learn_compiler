# Chunk Research: chunk_f3f4b167832b_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 9884-12216

## Scope

This chunk covers a generated AMD GC 11.0.3 register shift/mask header segment. It contains preprocessor constants only: `#define` macros for register bit-field shifts and masks, grouped by hardware register comments and several `addressBlock` comments. There are no functions, types, runtime statements, loops, branches, or direct register accesses in this range.

The line range starts in the middle of the `DB_DEBUG5` register block: earlier `DB_DEBUG5__*__SHIFT` definitions are above line 9884, while this chunk contains the remaining `DB_DEBUG5` shifts and all visible `DB_DEBUG5` masks. It then covers depth-buffer, render-backend, graphics backend, color-buffer, GCEA, SPI, and RMI register-field macros. The chunk ends after `RMI_TCIW_FORMATTER1_CNTL__ALL_FAULT_RET1_DATA_MASK`, immediately before the next chunk's `RMI_SCOREBOARD_CNTL` block.

The chunk contains 2,192 `#define` lines: 1,089 shift macros and 1,103 mask macros across 127 visible register names. The shift/mask count is uneven because the chunk begins after some `DB_DEBUG5` shift definitions from the previous range.

## APIs and Entry Points

This header segment exports source-level macro constants consumed by AMDGPU register programming code. The naming contract is:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned mask for the same field.

There are no C-callable entry points. The exported API surface is the set of exact preprocessor tokens that driver code, generated register tables, and bitfield helper macros can reference.

The visible macro families are:

- `DB_*` macros for depth-buffer debug, fine-grain clock-gating overrides, FIFO depths, and tile/cache behavior.
- `CC_RB_*` and `GB_*` macros for render-backend redundancy, backend-disable masks, graphics backend address topology, GPU ID, backend mapping, and RB daisy-chain ordering.
- `CB_*` macros for color-buffer hardware controls, DCC configuration, memory arbitration, SRAM clock-gating override, cache evict points, and low-level chicken/debug fields.
- `GCEA_*` macros for the graphics client/event arbiter style register block: DRAM and IO client-to-group maps, group-to-VC maps, lazy settings, CAM controls, burst settings, priority age/queuing/fixed/urgency/quantum controls, SDP arbitration, credit and reserve tables, request control, latency sampling, memory access monitor controls, EDC counters, DSM controls, GL2C/XBR credits, probe control/map, error status, backdoor credit counters, RRET reserve, and enable state.
- `SPI_*` macros for small SPI PQ/event and export throttle controls.
- `RMI_*` macros for request/memory-interface control and status: general controls, status/error reporting, subblock FIFO/inflight status, crossbar config, probe pop logic, UTC XNACK/misc control, demux arbitration, UTCL1 control, UTC unit config, and TCIW formatter controls.

## Register Block Inventory

Visible register groups and boundaries:

- Lines 9884-9919: tail of `DB_DEBUG5`, continuing a register block from the previous chunk.
- Lines 9920-10010: `DB_FGCG_SRAMS_CLK_CTRL`, `DB_FGCG_INTERFACES_CLK_CTRL`, and `DB_FIFO_DEPTH4`.
- Lines 10011-10077: `CC_RB_REDUNDANCY`, `CC_RB_BACKEND_DISABLE`, `GB_ADDR_CONFIG`, `GB_BACKEND_MAP`, `GB_GPU_ID`, `CC_RB_DAISY_CHAIN`, and `GB_ADDR_CONFIG_READ`.
- Lines 10078-10274: `CB_HW_CONTROL_4`, `CB_HW_CONTROL_3`, `CB_HW_CONTROL`, `CB_HW_CONTROL_1`, `CB_HW_CONTROL_2`, `CB_DCC_CONFIG`, `CB_HW_MEM_ARBITER_RD`, `CB_HW_MEM_ARBITER_WR`, `CB_FGCG_SRAM_OVERRIDE`, `CB_DCC_CONFIG2`, `CHICKEN_BITS`, and `CB_CACHE_EVICT_POINTS`.
- Lines 10274-11264: `addressBlock: gc_gceadec`, covering DRAM/IO maps, DRAM/IO priority controls, and SDP arbitration, priority, credit, tag, VCC, and first VCD reserve registers.
- Lines 11265-11825: `addressBlock: gc_gceadec2`, continuing GCEA SDP reserve/request registers and covering GCEA miscellaneous, latency sampling, MAM, EDC, DSM, GL2C/XBR, probe, error, and miscellaneous status/control registers.
- Lines 11826-11930: `addressBlock: gc_gceadec3`, covering GCEA SDP backdoor command/data/misc credit registers, RRET memory reserve, EDC counter 3, and SDP enable.
- Lines 11931-11959: `addressBlock: gc_spipdec2`, covering `SPI_PQEV_CTRL` and `SPI_EXP_THROTTLE_CTRL`.
- Lines 11960-12216: `addressBlock: gc_rmi_rmidec`, covering RMI general control/status, RMI subblock status, RMI XBAR/probe/UTC/demux/UTCL1 controls, UTC unit config, and TCIW formatter controls.

## Control Flow

There is no executable control flow. The only ordering is declarative:

1. A register comment identifies a hardware register.
2. Shift macros for that register's fields are emitted.
3. Mask macros for the same fields normally follow.
4. Related registers are grouped under an `addressBlock` comment when the generator emits a new hardware decode block.

The implied downstream flow is that C code includes this header, combines values with the shift and mask constants, and passes the resulting bit patterns to AMDGPU register read/modify/write helpers. This chunk itself does not perform validation, bounds checks, ordering constraints, or side effects.

## State and Data Model

The represented state is GPU hardware register state, not software-owned memory. Major state categories visible in this chunk are:

- Depth-buffer behavior and diagnostics: `DB_DEBUG5` exposes switches for tile cache preload/prefetch, secondary mip tail compression, clear-value update behavior, VRS conflict handling, NoZ power saving, HTILE harvesting, Z/S residency checks, PRT/XNACK behavior, clock separation, and spare bits. `DB_FIFO_DEPTH4` describes OSB table, scoreboard, and event FIFO depths.
- Fine-grain clock gating: `DB_FGCG_SRAMS_CLK_CTRL` has one-bit overrides for 32 SRAM clock domains, while `DB_FGCG_INTERFACES_CLK_CTRL` overrides specific DB interface clocks such as SC quad/tile/wave/free-wave paths, CB export/RMI return, and RMI read/write requests.
- Render backend and graphics backend topology: `CC_RB_REDUNDANCY`, `CC_RB_BACKEND_DISABLE`, `CC_RB_DAISY_CHAIN`, `GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_READ`, `GB_BACKEND_MAP`, and `GB_GPU_ID` encode enabled/disabled RBs, failed RB indicators, pipe/interleave/packer/shader-engine/RB-per-SE geometry, backend maps, and a small GPU ID field.
- Color buffer configuration: `CB_HW_CONTROL*`, `CB_DCC_CONFIG*`, `CB_HW_MEM_ARBITER_RD/WR`, `CB_FGCG_SRAM_OVERRIDE`, `CHICKEN_BITS`, and `CB_CACHE_EVICT_POINTS` describe CB compression, control/debug/chicken switches, memory request arbitration, SRAM overrides, and cache eviction policy points.
- GCEA DRAM/IO arbitration: `GCEA_DRAM_*` and `GCEA_IO_*` registers map clients to groups, groups to VCs, combine/flush or lazy behavior, group/page bursts, priority aging, queuing, fixed priority, urgency, urgency masking, and per-priority quantums for read and write traffic.
- GCEA SDP and reserve state: `GCEA_SDP_*` registers control DRAM/final arbitration, DRAM/IO priority, credits, tag/VCC/VCD reserve values, request controls, backdoor command/data/misc credits, and SDP enablement.
- GCEA monitoring, error, and reliability state: `GCEA_LATENCY_SAMPLING`, `GCEA_MAM_CTRL*`, `GCEA_EDC_CNT*`, `GCEA_DSM_CNTL*`, `GCEA_PROBE_*`, `GCEA_ERR_STATUS`, and `GCEA_MISC*` expose latency sampling, monitor selection/masks, EDC counters, DSM mask/hash/control fields, probe routing, status/error flags, client resets, bypass controls, and mode switches.
- SPI flow controls: `SPI_PQEV_CTRL` and `SPI_EXP_THROTTLE_CTRL` expose a PQ/event control bit and export FIFO high/low watermark fields.
- RMI control/status: `RMI_GENERAL_CNTL*` covers mask mode, urgent handling, demux merge and arbitration behavior, reorder/write-combine controls, flush timer/disables, and RMI input handling. `RMI_GENERAL_STATUS` and `RMI_SUBBLOCK_STATUS*` expose queue/FIFO free space, inflight counts, UTC external-latency FIFO occupancy, PRT FIFO usage, and overflow/underflow/full/empty indicators.
- RMI routing and UTC/UTCL1 state: `RMI_XBAR_CONFIG`, `RMI_PROBE_POP_LOGIC_CNTL`, `RMI_UTC_XNACK_N_MISC_CNTL`, `RMI_DEMUX_CNTL`, `RMI_UTCL1_CNTL1`, `RMI_UTCL1_CNTL2`, and `RMI_UTC_UNIT_CONFIG` define crossbar mux/enables, probe FIFO depths and combine controls, XNACK timer/mode bits, demux arbitration override/timers, VM/page-response/invalidation controls, LFIFO/cache reduction controls, performance-event selectors, snoop/invalidation/permission overrides, fine-grain clock-gating disable, and TMZ request enable masks.
- RMI TCIW formatting: `RMI_TCIW_FORMATTER0_CNTL` and `RMI_TCIW_FORMATTER1_CNTL` define max inflight request fields, reorder disables, write-combine timeout/override behavior, fault return-data controls, and last-of-burst write-combine behavior.

Masks use integer constants with an `L` suffix. Consumers are responsible for aligning field values with the corresponding shift, preserving unrelated register bits, respecting hardware reset values, and sequencing writes where hardware requires it.

## Dependencies

This chunk depends on generated AMD ASIC register metadata for GC 11.0.3. The constants are meaningful only when used with companion register offset/address headers and the AMDGPU driver code that knows when and how to program these registers.

Important dependency surfaces:

- Exact token spelling is part of the source-level ABI for in-tree AMDGPU code. A typo or renamed macro can break compilation or redirect callers to a wrong instance-specific field if a similarly named macro exists.
- The shift and mask values must stay synchronized with hardware register definitions and with sibling generated headers for the same ASIC family.
- The `addressBlock` labels (`gc_gceadec`, `gc_gceadec2`, `gc_gceadec3`, `gc_spipdec2`, `gc_rmi_rmidec`) connect these macros to register address spaces defined elsewhere; this chunk does not include addresses.
- Register access helpers elsewhere are expected to perform read/modify/write, polling, clearing, or write-one-to-clear semantics as appropriate. This header only exposes bit positions and cannot encode side effects.
- Several register families are structurally paired or repeated, especially DRAM vs IO and read vs write GCEA controls, so generated consistency across related macro names is a dependency for maintainability and correct hardware programming.

No includes, conditional compilation, functions, global variables, structs, enums, or external library calls are introduced by this range.

## Risks and Edge Cases

- The chunk begins mid-register. `DB_DEBUG5__DISABLE_FORCE_ZMASK_EXPANDED__SHIFT` through `DB_DEBUG5__SPARE_BITS__SHIFT` are visible here, but earlier `DB_DEBUG5` shifts are in the previous chunk. A merged report must stitch this register together.
- The shift/mask imbalance is expected at this boundary, but automated audits that require equal counts per chunk would flag this slice unless they account for line-range splits.
- Incorrect masks or shifts silently misprogram hardware. There is no C type checking or runtime guard at the macro definition site.
- Several registers mix control, status, error, reset, and override semantics in nearby fields. For example, GCEA error/status fields and RMI status fields should not be treated like ordinary writable configuration bits without consulting the register access semantics in hardware docs or driver call sites.
- Clock-gating, cache, DCC, NoZ, HTILE, PRT/XNACK, UTCL1, and RMI reorder/write-combine controls are performance- and correctness-sensitive. Changing a bit value can affect memory ordering, fault handling, cache coherency, compression behavior, or power state transitions.
- Topology fields such as disabled backends, daisy-chain entries, address config, and backend maps must agree with fused hardware configuration. Using generic values across SKU variants risks enabling unavailable blocks or routing work incorrectly.
- Address/control split patterns are not explicit here. Consumers using GCEA or RMI fields must know whether a register is a normal RW config register, a sampled status register, a counter, a clear-on-read/write register, or an override/debug register.
- The generated naming style has many near-duplicates (`GCEA_DRAM_RD_*` vs `GCEA_DRAM_WR_*`, `GCEA_IO_RD_*` vs `GCEA_IO_WR_*`, `RMI_TCIW_FORMATTER0_*` vs `RMI_TCIW_FORMATTER1_*`). Copy/paste mistakes in consumers can compile while changing the wrong path.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the start of `DB_DEBUG5`, including `DB_DEBUG5__DISABLE_TILE_CACHE_PRELOAD__SHIFT` through `DB_DEBUG5__DISABLE_PSL_AUTO_MODE_FIX__SHIFT`, plus the surrounding `gc_rbdec` block that began before this line range.
- Earlier file chunks contain the file header, include guard start, generator/license context, and many prior GC register blocks. This chunk alone cannot verify whole-header guard closure or global ordering.
- Next chunk context begins with `RMI_SCOREBOARD_CNTL` after line 12216 and continues RMI scoreboard status/control fields. RMI VMID invalidation, flush, and scoreboard behavior cannot be fully described from this chunk alone.
- Companion `*_offset.h` or register-address headers are not present in this slice, so the report cannot map these field macros to numeric register addresses.
- Driver call sites that use these macros are outside this chunk. Any semantic claims about write ordering, reset values, or write-one-to-clear behavior remain inferred from field names and must be confirmed against consumers or hardware documentation.

## Summary

This chunk is a generated register-field map for AMD GC 11.0.3 hardware. It exports shift and mask macros for DB, RB/GB, CB, GCEA, SPI, and early RMI register families. The primary integration contract is exact macro naming and bit accuracy for downstream AMDGPU register programming. The main risks are boundary-split register definitions, silent hardware misconfiguration from bad bitfields, and dense near-duplicate control/status fields whose side effects are not encoded by the macros themselves.
