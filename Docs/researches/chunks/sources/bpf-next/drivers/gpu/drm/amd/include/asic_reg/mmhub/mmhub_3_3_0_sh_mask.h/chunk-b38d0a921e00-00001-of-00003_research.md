## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_3_0_sh_mask.h`

Purpose: This is an AMDGPU hardware register bitfield header for MMHUB 3.3.0, specifically the `mmhub_dagbdec` address block visible in this chunk. It defines C preprocessor constants for register field shifts and masks, enabling driver code to pack, extract, or modify MMHUB DAGB read/write arbitration, bandwidth, credit, clock-gating, pending-status, override, FIFO, and performance-counter fields.

Important symbols/configuration:
- Header guard: `_mmhub_3_3_0_SH_MASK_HEADER`.
- The file is entirely macro definitions; there are no functions, structs, enums, or includes in the visible chunk.
- `DAGB0_RDCLI0` through `DAGB0_RDCLI30` and `DAGB0_WRCLI0` through `DAGB0_WRCLI30` share a repeated client-control layout:
  - `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`
  - max/min bandwidth enable and value fields
  - `OSD_LIMITER_ENABLE`, `MAX_OSD`
- Read/write global controls include:
  - `DAGB0_RD_CNTL`, `DAGB0_WR_CNTL`
  - IO/GMI priority override controls
  - address/data DAGB controls
  - clock-gating controls such as `*_CGTT_CLK_CTRL` and `DAGB0_L1TLB_*_CGTT_CLK_CTRL`
- Credit-related registers include:
  - `DAGB0_RD_TLB_CREDIT`, `DAGB0_WR_TLB_CREDIT`
  - `DAGB0_WR_DATA_CREDIT`, `DAGB0_WR_MISC_CREDIT`
  - `DAGB0_WR_DATA_FIFO_CREDIT_CNTL1`, `DAGB0_WR_ATOMIC_FIFO_CREDIT_CNTL1`
- Status/diagnostic registers include:
  - `*_PENDING` busy masks, usually full-width `0xFFFFFFFFL`
  - FIFO and credit fullness masks
  - performance counter low/high/config fields, with the chunk ending mid-definition at `DAGB0_PERFCOUNTER0_CF`.

Dependencies: This header depends on consumers knowing the corresponding register addresses from another generated AMD register header. These macros only describe field positions and masks, not MMIO offsets or access methods. It is intended to be consumed by AMDGPU register helper macros or direct bit manipulation in driver code.

Integration role: This file is ABI/binary-tooling relevant because it encodes hardware register layout constants. Driver initialization, power management, memory hub arbitration, performance monitoring, and debug paths can use these masks to write exact 32-bit MMIO values expected by MMHUB 3.3.0 hardware.

Risks:
- Any incorrect shift or mask silently programs the wrong hardware bits.
- The heavy repetition across read/write client blocks increases copy-generation risk, though the visible layouts are mostly consistent.
- `L`-suffixed masks assume a suitable integer width in consumers; callers should avoid sign-extension issues when combining with wider types.
- This chunk is incomplete, ending inside the `DAGB0_PERFCOUNTER0_CFG` area, so later perf-counter definitions and the final header close are not visible.

Study notes:
- Treat this as generated hardware metadata, not hand-authored logic.
- Read and write paths mirror each other closely, but not perfectly: for example `DAGB0_WR_CNTL` has `UPDATE_FED` and `UPDATE_NACK`, while `DAGB0_RD_CNTL` has `SHARE_VC_NUM`.
- Client burst/lazy timer registers pack eight 4-bit client fields per 32-bit register.
- Pending/override registers commonly expose one bit per client across the full 32-bit mask.
- The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which is the key pattern for locating and applying fields.
