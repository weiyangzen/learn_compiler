## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`

**Purpose:** Generated-style AMDGPU register field header for MMHUB 3.0.0, specifically shift and mask constants for MMHUB DAGB/SDP register fields. It contains no executable code, only preprocessor definitions used to compose, extract, or update hardware register bitfields.

**Important symbols/configuration:** The visible chunk defines `_mmhub_3_0_0_SH_MASK_HEADER` include guard and many `#define` pairs following the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Major visible register groups include:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI23`: read client virtual channel, TLB credit checking, urgency, max/min bandwidth, OSD limiter, and max OSD fields.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI23`: matching write-client controls.
- `DAGB0_RD_CNTL`, `DAGB0_WR_CNTL`: bandwidth windows, round-robin controls, write update behavior.
- `DAGB0_RD_IO_CNTL`, `DAGB0_RD_GMI_CNTL`, `DAGB0_WR_IO_CNTL`, `DAGB0_WR_GMI_CNTL`: priority override and client ID fields.
- `DAGB0_*_CGTT_CLK_CTRL`: clock-gating / light-sleep delay and busy override controls.
- `DAGB0_*_MAX_BURST*` and `DAGB0_*_LAZY_TIMER*`: per-client 4-bit packed controls for clients 0-23.
- `DAGB0_RD_VC*_CNTL`, `DAGB0_WR_VC*_CNTL`: virtual-channel storage credit, bandwidth, and OSD controls.
- Credit/status registers such as `DAGB0_RD_TLB_CREDIT`, `DAGB0_WR_TLB_CREDIT`, `DAGB0_WR_DATA_CREDIT`, FIFO credit controls, pending/busy masks, and full/empty status masks.
- Performance counter controls: `DAGB0_PERFCOUNTER*_CFG`, `DAGB0_PERFCOUNTER_LO/HI`, `DAGB0_PERFCOUNTER_RSLT_CNTL`.
- SDP controls: `DAGB0_SDP_*` priority, VC maps, credits, reserves, error status, request controls, misc controls, arbitration controls, and fatal error status fields.

**Dependencies:** This header has no includes in the visible chunk. It depends only on the C preprocessor and the convention that other AMDGPU register headers/code know the corresponding register addresses and use these mask/shift names.

**Integration role:** Consumers likely include this alongside MMHUB 3.0.0 register offset headers to program AMD GPU MMHUB DAGB/SDP hardware. These constants are ABI/binary-tooling relevant because they encode exact hardware bit layouts; incorrect values would produce wrong MMIO register programming even though the C compiler cannot validate semantic correctness.

**Risks:** The file is highly repetitive and generated-looking, so copy/paste or generator errors are difficult to spot manually. Many masks occupy high bits, use `L`-suffixed constants, and assume 32-bit register semantics; callers must avoid shifting unmasked values or using signed arithmetic accidentally. The provided chunk ends mid-definition at `DAGB0_SDP_CGTT_CLK_CTRL__ON_DELAY_M`, so this is only a partial view and the file’s closing definitions/guard are unavailable here.

**Study notes:** Treat each `*_MASK` as the authoritative field width and each `*_SHIFT` as the insertion/extraction offset. The repeated RD/WR and client-indexed patterns are useful for sanity checking: many client registers share identical layouts, while special registers such as fatal error status and SDP request/error controls carry distinct semantics. For compiler or tooling study, this file is a good example of hardware interface description represented as C macros rather than typed structures.
