## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 9.4.1 register bitfield header. It defines C preprocessor `#define` constants for register field shifts and masks, not executable logic. The visible range starts mid-definition and ends truncated at `#defin`, so it is only a partial view.

Important symbol groups:

- `DAGB7_RDCLI10` through `DAGB7_RDCLI15` and `DAGB7_WRCLI0` through `DAGB7_WRCLI15`: per-client read/write controls for virtual channel selection, TLB credit checking, urgency thresholds, max/min bandwidth limits, OSD limiter enable, and max OSD fields.
- `DAGB7_RD_CNTL`, `DAGB7_WR_CNTL`: shared read/write bandwidth and IO-level control fields such as `SCLK_FREQ`, bandwidth windows, IO override, and shared VC number.
- `DAGB7_*_GMI_CNTL`, `*_ADDR_DAGB`, `*_DATA_DAGB`, `*_MAX_BURST*`, `*_LAZY_TIMER*`: DAGB/GMI tuning fields for credits, burst sizing, lazy timers, client slots, enable bits, jump-ahead, self-init disable, and identity fields.
- `DAGB7_RD_VC0_CNTL` through `DAGB7_RD_VC7_CNTL` and corresponding `WR_VC*`: per-virtual-channel credits and bandwidth/OSD limit fields.
- `DAGB7_*_CREDIT`, `*_PENDING`, `FIFO_*`, `*_CREDITS_FULL`: status/credit registers using full-width or packed masks for TLB, write data, misc credits, pending queues, and FIFO fullness/emptiness.
- `DAGB7_PERFCOUNTER_*`: performance counter low/high values and counter configuration fields, including select ranges, mode, enable, clear, triggers, and saturation behavior.
- `MMEA5_DRAM_*` and `MMEA5_GMI_*`: address block `mmhub_ea_mmeadec5` QoS/arbitration mapping. These map client IDs to groups, groups to virtual channels, lazy request accumulation, CAM depth/reorder behavior, page burst limits, priority aging/queuing/fixed/urgency coefficients, urgency masking, and quantized priority thresholds.

Dependencies are purely preprocessor-level: no includes, functions, types, or register addresses are visible in this chunk. These masks and shifts are meant to be consumed by AMDGPU register access code elsewhere, likely alongside companion headers that define register offsets. The ABI-relevant role is to encode hardware register layouts exactly; driver code can compose or extract fields by applying the `REG__FIELD_MASK` and `REG__FIELD__SHIFT` constants.

Risks and sharp edges:

- The file is highly repetitive; spec-generation or copy/paste mistakes would be hard to notice by review alone.
- Similar RD/WR, DRAM/GMI, ADDR/DATA, and client/group names make accidental cross-use plausible.
- Many masks cover high bits, including `0x80000000L` and `0xFFFFFFFFL`; tooling should preserve the intended 32-bit bit pattern despite the signed `L` suffix.
- Reserved fields such as `DAGB7_RESERVE*` expose full-width masks but should not be treated as safe programmable fields without hardware documentation.
- Partial chunk boundaries mean nearby context, include guards, register offsets, and any generated-file metadata are not visible.

Study notes: this header follows the conventional AMD register pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For packed arrays, client/group fields are often regular bit lanes: 2-bit CID group maps, 3-bit VC/group coefficients, 4-bit burst/lazy/client fields, 8-bit threshold fields, or full 32-bit bitmaps. Understanding the repeated layout families is more useful than reading each macro individually.
