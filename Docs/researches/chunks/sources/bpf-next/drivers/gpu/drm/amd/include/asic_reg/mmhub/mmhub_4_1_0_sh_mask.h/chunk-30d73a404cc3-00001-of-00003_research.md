## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for MMHUB 4.1.0, specifically the `mmhub_dagb_dagbdec` address block. It contains only preprocessor constants: `*_SHIFT` and `*_MASK` macros used to encode/decode fields inside 32-bit MMIO registers. There are no functions, structs, enums, or runtime logic in the visible portion.

Important symbol families:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI23`: per-read-client arbitration/bandwidth fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI23`: matching per-write-client fields with the same bit layout as read clients.
- `DAGB0_RD_CNTL`, `DAGB0_WR_CNTL`: global read/write DAGB bandwidth window and round-robin controls.
- `DAGB0_*_IO_CNTL`, `DAGB0_*_GMI_CNTL`: priority override controls for IO and GMI paths.
- `DAGB0_*_ADDR_DAGB`, `DAGB0_WR_DATA_DAGB`: DAGB enable, jump-ahead, self-init, and identity fields.
- `DAGB0_*_CGTT_CLK_CTRL`: clock-gating/light-sleep control fields including delays, hysteresis, disable bits, and busy override.
- `DAGB0_*_MAX_BURST*` and `DAGB0_*_LAZY_TIMER*`: packed 4-bit per-client configuration for clients `0-23`.
- `DAGB0_*_VC*_CNTL`, `DAGB0_*_IO_VC_CNTL`, `DAGB0_*_GMI_VC_CNTL`: virtual-channel bandwidth, credit, and outstanding request controls.
- `DAGB0_*_TLB_CREDIT`: packed TLB credit fields for `TLB0-TLB5`.
- Pending/status registers such as `DAGB0_RDCLI_*_PENDING`, `DAGB0_WRCLI_*_PENDING`, FIFO fullness/emptiness, and credit fullness masks.
- Performance counter definitions: `DAGB0_PERFCOUNTER_LO`, `HI`, `PERFCOUNTER0_CFG` through `2_CFG`, and `PERFCOUNTER_RSLT_CNTL`.
- SDP-related controls: `DAGB0_SDP_*` for bandwidth, priority override, VC mapping, credits, reserves, request controls, arbitration, latency sampling, and error status.
- Fatal error capture fields: `DAGB0_FATAL_ERROR_STATUS0` through `STATUS4` plus `DAGB0_FATAL_ERROR_CLEAR`.

Dependencies are implicit: this header is meant to be included by AMD DRM/MMHUB driver code together with companion register-offset headers. The macros provide field masks and shifts but not register addresses, access helpers, or type safety. Integration likely depends on common AMD register helper patterns that combine masks/shifts with read-modify-write operations, but those helpers are not visible in this chunk.

Risks and sharp edges:

- This is hardware ABI data. Incorrect masks or shifts can misprogram MMHUB arbitration, bandwidth limits, clock gating, SDP routing, or error handling.
- Some fields have `SHIFT` definitions without visible matching `MASK` definitions in this chunk, for example `DAGB0_RDCLI_ASK2DF_PENDING__NUM__SHIFT` and several fields in `DAGB0_WR_CNTL_MISC`, `DAGB0_SDP_ERR_STATUS`, `DAGB0_SDP_REQ_CNTL`, and `DAGB0_FATAL_ERROR_STATUS4`. That may be intentional, generated omission, or completed later outside the visible excerpt.
- Many repeated client macros share identical layouts. Copy-generation errors would be hard to spot manually because names differ only by client index.
- Masks use `L` suffix constants. Call sites should treat these as register-width values and avoid signed-width surprises in wider expressions.
- The chunk ends mid-definition at `DAGB1_RDCLI0__URG_HIGH__SHIFT`, so the DAGB1 section is incomplete in this view.

Study notes: read this file as a register map, not as executable code. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; values are intended for bit extraction as `(reg & MASK) >> SHIFT` or for composition as `(value << SHIFT) & MASK`. The visible structure shows a complete DAGB0 read/write path configuration surface, followed by the start of DAGB1, suggesting duplicated register layouts across DAGB instances.
