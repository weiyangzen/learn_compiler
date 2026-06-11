## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

**Purpose:**  
This chunk is a register bitfield mask/shift header for AMD GC 9.0 GPU hardware. It defines C preprocessor constants for Dynamic Inductive Droop Throttling (`DIDT`) and Error Detection/Correction (`EDC`) related registers, especially DBR, TCP, TA, TCI, and TD blocks.

**Important symbols/configuration:**  
The file exposes only `#define` constants, grouped by hardware register comments. Each register field generally has a `__SHIFT` and `MASK` macro, for example:

- `DIDT_DBR_CTRL0__*`: enables/reset/clock override/stall/tuning/auto-release/high-power threshold controls.
- `DIDT_DBR_CTRL1/2`: min/max power, max power delta, interval sizing, interval ratio.
- `DIDT_DBR_CTRL3`: GC DIDT enable, throttle policy, stall selection/force/delay, level-combine enables.
- `DIDT_DBR_STALL_PATTERN_*` and `DIDT_DBR_EDC_STALL_PATTERN_*`: packed 15-bit stall pattern fields.
- `DIDT_DBR_WEIGHT0_3`, `WEIGHT4_7`, `WEIGHT8_11`: four packed 8-bit weights per register.
- `DIDT_DBR_EDC_CTRL/STATUS/OVERFLOW/ROLLING_POWER_DELTA`: EDC enable/reset/status/throttle/overflow/power-delta fields.
- `*_STALL_EVENT_COUNTER`: 32-bit event counters for SQ, DB, TD, TCP, DBR.
- `TA_EDC_CNT`, `TCI_EDC_CNT`, `TCP_EDC_CNT_NEW`, `TD_EDC_CNT`: compact 2-bit EDC event counters for named internal RAM/FIFO structures.

**Dependencies:**  
No functions, types, or includes are visible in this chunk. The constants are intended to be consumed by AMDGPU driver code that reads/writes MMIO registers using these masks and shifts. The trailing `#endif` indicates this is the end of a guarded header, but the guard name is outside the visible chunk.

**Integration role:**  
This header is ABI/binary-tooling-relevant because it encodes hardware register layout. Driver code can compose register values by shifting field values with `__SHIFT` and masking with `MASK`, or decode hardware register reads using the same constants. The naming convention ties each macro to a specific register and field, making it suitable for generated or semi-generated register access code.

**Risks:**  

- Incorrect masks or shifts would silently program wrong hardware bits, potentially affecting GPU power throttling, stalls, or EDC reporting.
- Several `UNUSED_*` masks cover reserved bits; callers should avoid writing arbitrary values into those fields.
- Packed counter fields are mostly 2-bit wide in the EDC count registers, so consumers must expect saturation/wrap behavior depending on hardware semantics, which are not described here.
- The chunk starts mid-definition: `G_POWER_DELTA_OVERFLOW_MASK` appears without its full macro name prefix, so this partial view cannot verify the preceding register group.

**Study notes:**  

- The DIDT DBR area controls power-throttling behavior through thresholds, power deltas, stall policies, and stall patterns.
- EDC-related fields distinguish SEC/DED/SED style counters across GPU sub-block FIFOs/RAMs.
- Most full-register counters use `0xFFFFFFFFL`; packed status/control fields require careful mask-and-shift handling.
- Treat this file as a hardware contract, not business logic: correctness depends on matching the ASIC register specification.
