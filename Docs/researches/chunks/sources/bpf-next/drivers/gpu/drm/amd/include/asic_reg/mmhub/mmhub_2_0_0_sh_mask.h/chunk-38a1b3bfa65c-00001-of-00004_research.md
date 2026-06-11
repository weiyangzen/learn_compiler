## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for MMHUB 2.0.0. It defines `#define` constants for register field shifts and masks, not executable logic. The visible portion is guarded by `_mmhub_2_0_0_SH_MASK_HEADER` and is organized by MMHUB address blocks, mainly `mmhub_dagbdec` and the start of `mmhub_mmea_mmeadec`.

Important symbol patterns:

- `REGISTER__FIELD__SHIFT`: bit offset for a register field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.
- `DAGB0_RDCLI0` through `DAGB0_RDCLI18`: read-client configuration fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, urgency thresholds, max/min bandwidth controls, OSD limiter, and max outstanding requests.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI18`: analogous write-client configuration.
- `DAGB0_RD_CNTL` / `DAGB0_WR_CNTL`: shared read/write control fields for clock frequency, bandwidth windows, IO level override, and shared VC count.
- `DAGB0_*_GMI_CNTL`, `*_ADDR_DAGB`, `*_OUTPUT_DAGB_*`, `*_VCn_CNTL`, `*_CNTL_MISC`, and `*_TLB_CREDIT`: tuning surfaces for credits, virtual channels, bursts, timers, DAGB enablement, TLB credits, and client/VC routing.
- `DAGB0_*_CGTT_CLK_CTRL`: clock-gating/light-sleep override controls, with repeated fields like `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and `LS_OVERRIDE_*`.
- Pending/status registers such as `DAGB0_RDCLI_ASK_PENDING`, `DAGB0_WRCLI_GO_PENDING`, and related `*_BUSY_MASK` values expose full-width busy bitmaps.
- Performance counter fields include `DAGB0_PERFCOUNTER_LO`, `DAGB0_PERFCOUNTER_HI`, `DAGB0_PERFCOUNTER{0,1,2}_CFG`, and `DAGB0_PERFCOUNTER_RSLT_CNTL`.
- `DAGB0_RESERVE0` through `DAGB0_RESERVE131` are full-width reserved register masks.
- `MMEA0_DRAM_*_CLI2GRP_MAP*`, `MMEA0_DRAM_*_GRP2VC_MAP`, and `MMEA0_DRAM_*_LAZY` begin DRAM client-to-group, group-to-VC, and lazy timing mappings.

Dependencies are implicit C preprocessor use only. This header depends on consumers including it alongside the corresponding register address header, because this file provides field positions and masks but not register offsets. It has no functions, structs, includes, or runtime dependencies in the visible chunk.

Integration role: AMDGPU MMHUB code can use these constants to compose MMIO register values safely, typically by clearing a `_MASK` and inserting a shifted field value using the matching `_SHIFT`. The constants form part of the hardware ABI between the driver and AMD ASIC register layout, so bit accuracy is critical.

Risks:

- The file is highly repetitive; copy-generation or manual-edit errors in a single mask/shift pair could silently program the wrong hardware bits.
- Many fields are full-width `0xFFFFFFFFL`; consumers must avoid treating those as narrow booleans.
- The `L` suffix means constants are `long`; width assumptions can vary by C environment, though kernel builds usually handle these patterns consistently.
- The visible chunk ends mid-definition at `MMEA0_DRAM_WR_LAZY__GROUP1_DELAY__SHIFT`, so this is not a complete view of the file and should not be used to validate full header integrity.

Study notes: read the names hierarchically: block/register/field. `RD` and `WR` variants mirror each other heavily. `CLI` refers to clients, `VC` to virtual channels, `CID` to client IDs, `DAGB` to the arbitration/dispatch block in this MMHUB area, and `CGTT_CLK_CTRL` to clock-gating controls. For actual programming semantics, this header must be paired with address definitions and the driver code that writes these registers.
