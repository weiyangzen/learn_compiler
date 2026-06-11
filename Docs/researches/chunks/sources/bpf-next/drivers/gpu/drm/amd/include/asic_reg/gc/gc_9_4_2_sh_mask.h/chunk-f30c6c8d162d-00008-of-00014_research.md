## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a generated-style AMD GPU register field mask/shift header for the GC 9.4.2 graphics block. It contains only preprocessor constants: no functions, types, includes, or executable logic are visible. The constants encode bit positions and masks for MMIO register fields used by AMDGPU driver code when composing or decoding hardware register values.

Important visible groups include DB/RMI/RLC performance counter programming, RLC SPM perfmon ring setup, GPU IOV perf counter access, and many clock/power gating controls under `addressBlock: gc_pwrdec`. Naming follows `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, for example `DB_PERFCOUNTER0_SELECT__PERF_SEL_MASK`, `RLC_SPM_PERFMON_CNTL__PERFMON_SAMPLE_INTERVAL_MASK`, and `CGTT_SPI_CLK_CTRL__REG_OVERRIDE_MASK`.

The perfmon section defines fields for counter event selection, counter modes, SPM ring base/size, segment sizes, mux select address/data, read pointers, and sample delay registers for blocks such as `CPG`, `CPC`, `CPF`, `CB`, `DB`, `PA`, `GDS`, `IA`, `SC`, `TCC`, `TCP`, `TA`, `TD`, `VGT`, `SPI`, `SQG`, `SX`, and `RMI`. The masks show a mix of full 32-bit fields, low-byte delay fields, 16-bit high address fields, and packed per-SE/per-core line counts.

The `gc_pwrdec` section defines clock-gating and power-management register fields. `CGTS_*` registers cover shader/compute-unit clock gating state machine controls and per-CU sub-block controls for SP, LDS, SQ, TA, SQC, and TCPI. The repeated `CGTS_CU0` through `CGTS_CU15` pattern indicates per-CU field layouts with common low/high half packing for paired units such as `SP00`/`SP01` or `SP10`/`SP11`.

`CGTT_*_CLK_CTRL` registers expose clock-gating timing and override bits for SPI, PC, BCI, PA, SC, SQG, and SX blocks. Common fields include `ON_DELAY`, `OFF_HYSTERESIS`, soft-stall override bits, clock override bits, and `REG_OVERRIDE`. `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, and `SQ_LDS_CLK_CTRL` expose per-shader-harvest-style `FORCE_CU_ON_SH0/SH1` masks. `SQ_POWER_THROTTLE` and `SQ_POWER_THROTTLE2` define packed fields for min/max power, phase offset, interval sizing, ratio, and reference-clock selection.

Dependencies are implicit: this header is meant to be consumed by AMDGPU C sources together with matching register address headers and helper macros for read-modify-write operations. The constants themselves are ABI/binary-tooling-relevant because incorrect masks or shifts would directly produce invalid MMIO writes.

Main risks are hardware-specific correctness and partial-field writes. Reserved masks are present and should generally be preserved unless the hardware programming guide says otherwise. Many field layouts are repetitive but not perfectly identical: some CU TA/SQC registers omit `SQC` fields, and some `CGTT_SC/SX` registers have missing or shifted reserved regions. Code using these constants should avoid assuming every numbered register has identical fields.

Study notes: read this file as a register schema, not hand-written driver logic. Pair each `*_MASK` with its `*_SHIFT`, verify width from the mask before composing values, and cross-check with the matching address header to understand which MMIO register each field belongs to.
