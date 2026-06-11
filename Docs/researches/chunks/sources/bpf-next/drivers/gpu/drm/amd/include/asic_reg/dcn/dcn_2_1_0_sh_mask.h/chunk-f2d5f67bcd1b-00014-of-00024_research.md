## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`

Partial view of an ASIC register bitfield header for AMD DCN 2.1.0 display hardware. This chunk is entirely preprocessor definitions of `__SHIFT` and `__MASK` constants, grouped by `addressBlock` comments. Its purpose is to provide the bit layout contract for MMIO register programming: callers combine these constants with register addresses defined elsewhere to pack/unpack hardware control and status fields.

Important visible symbol families:
- `OTG5_*`: timing generator fields such as DRR (`OTG_DRR_CONTROL`), DSC start position, and pipe update status. These define flip/update pending/taken bits and timing coordinates.
- `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_*`: output timing controller misc and memory-power controls. These are low-level muxing, clock-gating, and power-state selectors.
- `DC_PERFMON17_*` and `DC_PERFMON18_*`: performance monitor counter control/state/value registers. Repeated layouts show a templated perf-counter block with event select, counted-value type, interrupt enable/ack, and 64-bit-ish value split across HI/LOW fields.
- `DC_I2C_*`: display I2C/DDC engine control, arbitration, interrupts, per-DDC setup/speed, transaction descriptors, data FIFO/indexing, EDID detect, and read-request interrupts.
- `DIG_SOFT_RESET`, `DIO_*`: digital-output soft resets, memory power status, clock gates, HDMI RX status timer, and generic/PSP interrupt plumbing.
- `HPD0_*` through `HPD4_*`: hotplug-detect status/control/filter/timing registers, repeated per HPD pin.
- `DP_AUX0_*` through `DP_AUX3_*`: DisplayPort AUX engine control/status/data/DPHY timing plus GTC sync control/status. These are heavily replicated per AUX channel.

Dependencies and integration role:
- This header depends only on the C preprocessor, but semantically depends on companion register-offset definitions and register access helpers not shown here.
- Integration is hardware-facing: display driver code uses these masks/shifts to encode fields into registers and decode status/interrupt bits. Because these are exact hardware layouts, they are effectively ABI-level within the driver-to-ASIC interface.

Risks visible in this chunk:
- The file is highly repetitive and lane/channel-indexed (`OTG5`, `HPD0..4`, `DP_AUX0..3`, `DC_PERFMON17/18`), so copy/paste or generation mistakes would be hard to spot and could silently target the wrong block.
- Several registers use write-1-to-ack / clear semantics (`*_ACK`, `*_TAKEN_CLEAR`, interrupt ack fields). Misuse can lose events or leave interrupts stuck.
- Status/control naming is close but distinct (`REQ`, `DONE`, `PENDING`, `ACTIVE`, `MASK`), which makes call-site confusion easy.
- Power/clock gating macros (`*_GATE_DIS`, `*_PWR_FORCE`, `*_PWR_DIS`) are especially sensitive: wrong bits can cause hangs or inaccessible blocks rather than simple logic bugs.

Study notes:
- Read this as a generated schema, not handwritten logic. The naming pattern is the key: `REGISTER__FIELD__SHIFT/MASK`.
- `addressBlock` comments are the best way to segment the file mentally; each block corresponds to a hardware subsystem.
- Repeated register layouts across instances are useful for validation: if one channel’s macro looks different, that is likely meaningful.
- For later code reading, start from call sites that reference one family at a time, especially `DC_I2C_*`, `HPD*`, or `DP_AUX*`, since those blocks expose the clearest software state machines.
