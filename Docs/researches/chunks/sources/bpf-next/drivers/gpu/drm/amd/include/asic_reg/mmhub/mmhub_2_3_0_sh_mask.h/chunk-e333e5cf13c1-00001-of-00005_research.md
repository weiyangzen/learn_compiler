## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`

**Purpose:** Partial AMD GPU register bitfield header for MMHUB 2.3.0, specifically visible `mmhub_dagbdec` definitions. It provides C preprocessor constants for register field shifts and masks, used to compose or decode 32-bit MMIO register values.

**Important symbols/configuration:** The visible chunk defines repeated `__SHIFT` and `_MASK` pairs for `DAGB0_*` registers. Major groups include `DAGB0_RDCLI0` through `DAGB0_RDCLI30`, matching `DAGB0_WRCLI0` through `DAGB0_WRCLI30`, with common fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`. Control groups include read/write `*_CNTL`, `*_GMI_CNTL`, `*_ADDR_DAGB`, clock-gating controls `*_CGTT_CLK_CTRL`, per-VC controls `*_VC0_CNTL` through `*_VC7_CNTL`, credit controls, pending-status masks, and client packing registers for max burst/lazy timer values.

**Dependencies:** This chunk has no includes and exposes only macros under the include guard `_mmhub_2_3_0_SH_MASK_HEADER`. It depends implicitly on users knowing the corresponding register address definitions from other AMD ASIC register headers, but those files are not visible here.

**Integration role:** Code that programs AMD MMHUB/DAGB registers can use these masks and shifts with register read-modify-write helpers. The naming convention ties fields to hardware register names, allowing driver code to avoid hard-coded bit arithmetic when configuring read/write clients, virtual channels, bandwidth windows, credits, OSD limits, clock gating, and pending-status checks.

**Risks:** Values are hardware-contract constants; incorrect edits can silently corrupt MMIO programming. Many groups are highly repetitive, so copy/paste or generator errors are plausible and hard to spot manually. Masks use `L` suffix constants and assume 32-bit register layouts; callers must still shift values correctly and avoid passing values wider than the masked field. The supplied chunk ends mid-definition at `DAGB0_WR_TLB_CREDIT__TLB`, so this is not a complete file view.

**Study notes:** Treat this as generated ABI-like hardware description rather than algorithmic code. Useful patterns: `SHIFT` gives the starting bit, `MASK` gives the occupied bit range. Repeated client pack registers map eight 4-bit clients per 32-bit register. `RD` and `WR` sections mirror each other closely, which is important when comparing read-path and write-path MMHUB configuration.
