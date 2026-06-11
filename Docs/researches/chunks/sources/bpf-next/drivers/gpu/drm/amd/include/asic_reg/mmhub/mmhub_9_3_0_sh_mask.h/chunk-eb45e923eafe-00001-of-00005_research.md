## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`

**Purpose:**  
Partial AMDGPU MMHUB 9.3.0 register field mask/shift header. It defines C preprocessor constants for bit positions and masks used to program or decode MMHUB DAGB decoder registers, mainly `DAGB0_*` and the beginning of `DAGB1_*`.

**Important Symbols / Configuration:**  
- Header guard: `_mmhub_9_3_0_SH_MASK_HEADER`.
- Register field convention:
  - `REGISTER__FIELD__SHIFT` gives the bit offset.
  - `REGISTER__FIELD_MASK` gives the masked bit range.
- Visible register groups include:
  - `DAGB0_RDCLI0` through `DAGB0_RDCLI15`: read client virtual channel, TLB credit checking, urgency thresholds, bandwidth limits, OSD limits.
  - `DAGB0_WRCLI0` through `DAGB0_WRCLI15`: matching write client controls.
  - `DAGB0_RD_CNTL`, `DAGB0_WR_CNTL`: shared read/write control fields such as `SCLK_FREQ`, bandwidth windows, IO level override, and shared VC count.
  - `DAGB0_*_GMI_CNTL`: EA credit, level, max burst, lazy timer.
  - `DAGB0_*_ADDR_DAGB`, `DAGB0_WR_DATA_DAGB`: DAGB enable, jump-ahead, self-init disable, `WHOAMI`.
  - `DAGB0_*_VC[0-7]_CNTL`: per-virtual-channel storage/EA credit, bandwidth, and OSD limit fields.
  - Pending/status registers such as `DAGB0_RDCLI_*_PENDING` and `DAGB0_WRCLI_*_PENDING` expose full-width `BUSY` masks.
  - Clock-gating controls: `*_CGTT_CLK_CTRL` for RD/WR, L1TLB, and ATCVM paths.
  - Performance counter definitions: `DAGB0_PERFCOUNTER_*`.
  - Reserved full-width registers: `DAGB0_RESERVE0` through `DAGB0_RESERVE17`.
  - Start of `DAGB1_RDCLI*` and `DAGB1_RD_*` definitions appears near the end of the chunk.

**Dependencies:**  
This header has no includes and no functions. It depends only on the C preprocessor and the surrounding AMDGPU register-access code using these macros with MMIO read/write helpers or bitfield helpers.

**Integration Role:**  
This file is hardware ABI/register-description source for AMDGPU. It lets driver code manipulate MMHUB 9.3.0 registers without hardcoding bit positions inline. It is likely paired with address-definition headers for the same block; this chunk provides masks/shifts, not register addresses.

**Risks:**  
- Values are hardware-contract constants; incorrect edits can cause GPU memory hub misconfiguration, hangs, performance regressions, or invalid diagnostics.
- Heavy repetition means copy/paste mistakes are easy, especially across `RD`/`WR`, `DAGB0`/`DAGB1`, and client index ranges.
- Many masks use `L` suffix and full-width values like `0xFFFFFFFFL`; consumers should treat them as 32-bit register masks despite host C integer width differences.
- The provided chunk ends mid-definition at `DAGB1_RD_CNTL_MISC__EA_POOL_CREDIT_`, so this is not a complete view of the file.

**Study Notes:**  
The visible layout is highly regular. Study one client-control block, then generalize: client registers map fields like virtual channel, urgency, bandwidth, and OSD into fixed bit ranges; VC control registers map credits and bandwidth controls; packed client burst/timer registers store eight 4-bit client or VC values per 32-bit register. This header is best read alongside the matching register-address header and the AMDGPU code that writes MMHUB/DAGB configuration.
