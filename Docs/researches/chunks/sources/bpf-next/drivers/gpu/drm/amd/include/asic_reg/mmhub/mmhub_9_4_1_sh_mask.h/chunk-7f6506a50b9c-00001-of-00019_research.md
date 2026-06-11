## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is the beginning of an AMDGPU MMHUB ASIC register bitfield header. It defines preprocessor constants for register field shifts and masks for `mmhub_9_4_1`, specifically visible address blocks `mmhub_dagb_dagbdec0` and the start of `mmhub_dagb_dagbdec1`. There is no executable logic; its role is to provide compile-time register layout metadata used by driver code that programs or decodes MMHUB/DAGB registers.

Important symbols are generated-style macros of the form:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The visible register families include `DAGB0_*` and `DAGB1_*`. `DAGB0` is more complete in this chunk, covering read clients, write clients, virtual-channel controls, clock-gating controls, credit controls, pending/busy status registers, FIFO status, performance counters, and reserved registers. `DAGB1` begins with the same read-client/read-control pattern before the chunk cuts off.

Notable repeated configurations:

- `DAGB*_RDCLI0..15` and `DAGB*_WRCLI0..15`: per-client fields for `VIRT_CHAN`, `CHECK_TLB_CREDIT`, urgency thresholds, max/min bandwidth enable/value, OSD limiter enable, and max OSD.
- `DAGB*_RD_CNTL` / `DAGB*_WR_CNTL`: shared control fields such as `SCLK_FREQ`, bandwidth windows, IO level override/compliance, and shared VC count.
- `DAGB*_RD_GMI_CNTL` / `DAGB*_WR_GMI_CNTL`: EA credit, level, max burst, and lazy timer fields.
- `DAGB*_RD_ADDR_DAGB`, `DAGB*_WR_ADDR_DAGB`, `DAGB0_WR_DATA_DAGB`: DAGB enable, jump-ahead enable, self-init disable, and `WHOAMI`.
- `*_MAX_BURST*` and `*_LAZY_TIMER*`: packed 4-bit values for VCs or clients, usually covering 8 fields per 32-bit register.
- `*_CGTT_CLK_CTRL`: clock-gating timing and override fields, including `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and LS override bits.
- `DAGB0_PERFCOUNTER*`: performance counter value and configuration fields.
- `DAGB0_*_PENDING`, `FIFO_*`, `*_CREDITS_FULL`: full-width or wide busy/status masks.

Dependencies are minimal and C-preprocessor-only. The file has an include guard `_mmhub_9_4_1_SH_MASK_HEADER` and depends on consumers combining these masks/shifts with corresponding register address definitions from other headers. The `L` suffix on masks makes them long integer constants, which matters for C integer typing in bit operations.

Integration role: this header is part of the AMD DRM ASIC register description layer. Driver code can use these constants to construct register values, extract fields from MMIO reads, and keep bit positions synchronized with the hardware specification for MMHUB 9.4.1.

Risks:

- These constants must exactly match hardware; an incorrect mask or shift can silently program the wrong bits.
- The heavy repetition makes copy/paste or generator mistakes hard to spot manually.
- Consumers must apply both mask and shift correctly; masks are already positioned, while shifts are raw bit offsets.
- The chunk ends mid-definition at `DAGB1_RD_CNTL_MISC__IO_EA_CREDIT__SHIFT`, so any analysis of the rest of `DAGB1` or file closure is unavailable here.

Study notes:

- Treat this as generated hardware ABI data, not ordinary hand-authored logic.
- Learn the naming convention first: prefix identifies DAGB instance and register, middle identifies field, suffix says whether it is a shift or mask.
- Compare paired read/write blocks: most field layouts are intentionally mirrored.
- For debugging register values, use `value & FIELD_MASK` then shift by `FIELD__SHIFT`; for writing, shift the field value first and mask it before OR-ing into the register value.
