## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

Partial header chunk defining C preprocessor bitfield metadata for AMD GC 9.4.3 shader/GPU registers. The visible content is almost entirely `#define` constants of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, used to pack, unpack, or test fields in 32-bit hardware register values.

Important visible register groups:

- SPI counters/debug/trap-screen fields: `SPI_CSQ_WF_ACTIVE_COUNT_*`, `SPI_LB_DATA_*`, `SPI_P[0-1]_TRAP_SCREEN_*`.
- `xcd0_gc_tpdec`: texture/data path control and status fields, including `TD_CNTL`, `TD_STATUS`, `TD_POWER_CNTL`, TD/TA EDC status, DSM/error-injection controls, and `TA_CNTL`, `TA_STATUS`.
- `xcd0_gc_gdsdec`: GDS configuration, busy/status bits, protection fault reporting, EDC counters/status, DSM controls, and watchdog fields.
- `xcd0_gc_rbdec`: depth/color backend controls such as `DB_DEBUG*`, cache/watermark/FIFO controls, `GB_ADDR_CONFIG`, backend redundancy/disable registers, tile/macrotile mode definitions, and CB hardware control/arbitration/DCC controls.
- `xcd0_gc_ea_gceadec`: graphics client/EA arbitration and priority mapping for DRAM and IO read/write paths, including client-to-group maps, group-to-VC maps, lazy accumulation, CAM depth/reorder limits, burst limits, priority aging/queuing/fixed/urgency, and quantization thresholds.

Dependencies are implicit: this header provides constants consumed by AMDGPU kernel driver code and related register access helpers. It contains no functions, types, includes, or runtime logic in the visible chunk. Its correctness depends on matching the corresponding hardware register address header and AMD GC 9.4.3 register specification.

Integration role: these masks/shifts are ABI-adjacent hardware interface definitions. Driver code can use them with register read/write macros to configure GPU blocks, decode fault/status registers, apply workarounds, tune cache/FIFO behavior, or report EDC/protection errors. The repeated `GB_TILE_MODE0` through `GB_TILE_MODE31` and `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15` definitions expose table-like hardware register layouts with identical fields per entry.

Risks:

- Any incorrect mask/shift can silently program the wrong hardware bits, causing rendering faults, hangs, broken power behavior, bad error reporting, or memory/tile-layout corruption.
- Several fields are control/debug/workaround oriented, for example `*_CHICKEN*`, `DISABLE_*`, `FORCE_*`, DSM/error injection, and cache arbitration knobs; casual changes are high risk.
- The chunk starts mid-token with `IVE_COUNT_6__COUNT__SHIFT`, so this is not a standalone file view and earlier context such as header guards or preceding SPI definitions is unavailable.
- Masks use `L` suffix constants; consumers should avoid signed-width surprises and use the project’s established register-field macros rather than open-coded arithmetic.

Study notes: read this as generated register-schema data, not hand-written behavior. The useful pattern is `value = (reg & FIELD_MASK) >> FIELD_SHIFT`, or writing by clearing `FIELD_MASK` and OR-ing a shifted field value masked into position. Pay special attention to address block comments; they organize symbols by GPU sub-block and make it easier to map a register name to the hardware unit being configured.
