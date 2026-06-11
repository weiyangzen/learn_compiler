## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GFX11/GC 11.0.0. It defines `#define` constants for register field shifts and masks, used by C code to compose, extract, or validate MMIO register values. The visible content is only macro data; there are no functions, structs, includes, or executable logic.

Important symbol families visible here:

- `*_PERFCOUNTER*_SELECT`, `*_SELECT1`, `*_MODE`, `*_CFG`, and `*_CNTL`: performance counter selectors and control fields for GL2C, GL2A, GL1C, CHC, CHCG, CB, DB, RMI, GCR, PA_PH, UTCL1, GL1A, GL1H, CHA, and GUS blocks.
- `RLC_SPM_*`: streaming performance monitor ring setup, mux select programming, accumulation RAM/control/status, pause/status, clock counts, RSPM request/return operations, and command acknowledgement fields.
- `GRTAVFS_*`, `GRTAVFS_SE_*`, `RTAVFS_*`: RTAVFS address/data/control/status, target frequency/voltage, reset, PSM, and clock control masks for global and shader-engine variants.
- `CP_*_UCODE_*`, `CP_*_IC_*`, `CP_*_DC_*`, `CP_*BOUND_*`: command processor microcode RAM access and instruction/data cache base, bound, VMID, execution-disable, and cache-policy field definitions.
- `RLC_*`: run-list controller control/status, timers, clock gating, power gating, doorbells, UTCL1 controls/errors, interrupts, SRM indexed access, semaphores, shader profiling, and miscellaneous general-purpose registers.

Dependencies are implicit: driver code including this header must pair these masks/shifts with register address definitions from nearby generated ASIC headers. The macros use the common AMD naming convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, enabling generic helpers such as “set field by mask/shift” patterns elsewhere in the DRM AMDGPU stack.

Integration role: this header is ABI-adjacent hardware interface metadata. It lets the kernel program GC 11.0.0 hardware registers without embedding numeric bit layouts inline. The visible areas cover performance monitoring, power/clock gating, RLC firmware/control paths, CP firmware/cache setup, doorbell routing, and error/status inspection.

Risks and sharp edges:

- The chunk begins mid-definition (`SEL1__SHIFT`), so earlier context is missing.
- These values must match silicon documentation exactly; a wrong mask or shift can silently program unrelated hardware bits.
- Reserved masks are defined and should generally be preserved or written only according to hardware requirements.
- Some related fields have nonuniform naming/order, for example `CB_PERFCOUNTER0_SELECT1__PERF_MODE3__SHIFT` at `0x18` and `PERF_MODE2__SHIFT` at `0x1c`, unlike several earlier blocks where mode2 precedes mode3.
- Several masks omit the `0x` width pattern consistency seen elsewhere, e.g. `RLC_SERDES_CTRL__BPM_BROADCAST_MASK 0x000001L`; consumers should treat them as numeric constants, not infer field width from formatting.

Study notes: read this as a register map, not normal handwritten code. Group by prefix first (`RLC`, `CP`, `GRTAVFS`, performance block names), then by register, then by field. For any driver behavior investigation, search for the register macro prefix in source files to see which fields are actually written or polled.
