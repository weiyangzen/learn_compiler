## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`

Purpose: this is an AMD GPU MMHUB 9.1 hardware register bitfield header. The visible chunk defines `#define` constants for register field shifts and masks, not executable logic. It is guarded by `_mmhub_9_1_SH_MASK_HEADER` and licensed under the MIT-style AMD notice.

Important symbols/configuration:
- Register block comment: `addressBlock: mmhub_dagbdec`.
- Read client controls: `DAGB0_RDCLI0` through `DAGB0_RDCLI31`, each exposing identical fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, bandwidth enable/value fields, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Write client controls: `DAGB0_WRCLI0` through at least `DAGB0_WRCLI31`, with the same field layout as read clients.
- Global read/write DAGB controls: `DAGB0_RD_CNTL`, `DAGB0_WR_CNTL`, `*_GMI_CNTL`, `*_ADDR_DAGB`, and write-only visible `DAGB0_WR_DATA_DAGB`.
- Virtual-channel controls: `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC7_CNTL`, and `DAGB0_WR_VC0_CNTL` through a truncated `DAGB0_WR_VC7_CNTL`.
- Per-client burst/timer packing registers: `*_MAX_BURST0..3` and `*_LAZY_TIMER0..3` pack eight 4-bit client fields per 32-bit register.
- Clock-gating controls: `DAGB0_RD_CGTT_CLK_CTRL`, `DAGB0_L1TLB_RD_CGTT_CLK_CTRL`, `DAGB0_ATCVM_RD_CGTT_CLK_CTRL`, plus write-side equivalents, with `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and `LS_OVERRIDE*` bits.
- Pending/busy status masks: `DAGB0_RDCLI_ASK_PENDING`, `GO_PENDING`, `GBLSEND_PENDING`, `TLB_PENDING`, `OARB_PENDING`, `OSD_PENDING`, each using full-width `BUSY_MASK 0xFFFFFFFFL`.

Dependencies: visible code has no includes and no type dependencies. It depends only on C preprocessor macro use by other AMDGPU/MMHUB register access code. The paired address/register-name header is not visible here, so this file only supplies field layout, not register offsets.

Integration role: consumers combine these masks/shifts with MMIO read/modify/write helpers to program or decode MMHUB DAGB read/write arbitration, virtual-channel routing, credits, bandwidth throttling, lazy timers, burst limits, TLB credit behavior, clock gating, and busy status.

Risks:
- These constants encode hardware ABI. A wrong shift or mask can silently program the wrong MMIO bits.
- The repetitive generated style makes copy/paste drift hard to spot; many register families intentionally share layouts.
- Masks use `L` suffix; callers should avoid signed-width surprises and use suitable unsigned/register-sized types.
- This chunk is partial: it ends inside `DAGB0_WR_VC7_CNTL__MAX_OSD_MASK`, so the full header may contain additional macros and the final include-guard close.

Study notes:
- Pattern recognition matters: `RDCLI*`/`WRCLI*` are 32 individual clients; `VC*` are eight virtual channels; packed `CLIENT0..31` fields are grouped by 8 per register.
- Most client-control fields are encoded as `FIELD__SHIFT` plus `FIELD_MASK`, with value extraction typically being `(reg & MASK) >> SHIFT`.
- `*_CNTL_MISC` and `*_TLB_CREDIT` are read-side visible in this chunk and define shared credit pools / TLB credit partitioning, useful anchors when tracing MMHUB arbitration setup.
