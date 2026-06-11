## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.2 register field header. It defines C preprocessor constants for register bit positions (`__SHIFT`) and masks (`_MASK`) used by AMDGPU display code to compose, update, and decode MMIO register values. No functions or types are present in the visible chunk.

Important symbol groups visible here:

- `VPG8_*`: video packet generator fields for generic packet immediate updates, update-pending status, generic lock/conflict status, memory power, and ISRC data byte access.
- `DP_SYM32_ENC3_*`: DisplayPort 32-symbol encoder instance 3 fields covering encoder enable/reset, video FIFO control, MSA double buffering, pixel format, SDP/GSP packet controls `0..14`, audio SDP controls, metadata packet control, VBID, video stream enable/status, panel replay, CRC, symbol counting, ALPM sleep/wake, interrupt status, memory power, and spare registers.
- `DP_LINK_ENC3_*`: small link encoder clock/spare field set for link encoder instance 3.
- `DP_DPHY_SYM323_*`: DP DPHY symbol32 instance fields for DPHY enable/reset, precoder, mode/lane/output mode, status, VC rate control, SAT virtual channel configuration/status, eDP ASSR seed/config, ALPM timing, training pattern config/seeds/custom values, error status, and symbol/cycle counters.
- `MPCC0_*` through `MPCC3_*`: repeated MPC compositor channel control blocks with top/bottom selection, OPP routing, blending/alpha/global gain, stereo mode controls, update lock selection/status, background color, output gamma memory power, and idle/busy/disabled status.
- `MPCC_OGAM0_*`, `MPCC_OGAM1_*`, partial `MPCC_OGAM2_*`: output gamma/gamut-remap register fields, including LUT index/data/control, RAM A/B PWL region start/end/base/slope/offset fields, region LUT offsets/segment counts, gamut remap coefficient format/mode, and matrix coefficient pairs.

Dependencies are implicit: consumers must include this alongside matching register-address headers and AMD display register access helpers/macros. The constants are raw numeric ABI with hardware: names encode block instance, register, and field, while masks encode exact bit layout. The `L` suffix makes masks long integer constants, consistent with low-level register-manipulation macros.

Integration role: this file is not logic by itself; it is the hardware contract layer for DCN 4.2 display code. Driver routines use these constants to safely update individual fields without hard-coding bit offsets. Repeated instance prefixes (`ENC3`, `MPCC0..3`, `OGAM0..2`) allow shared implementation code to select the correct register/field set per display pipeline block.

Risks and caveats:

- This chunk begins mid-definition and ends truncated at `#de`, so the file view is incomplete.
- Any incorrect shift or mask can silently corrupt neighboring hardware fields.
- Many blocks are highly repetitive; copy/generated drift between instances is hard to review manually.
- Some masks cover multi-bit packed fields, so callers must shift and bound values correctly before applying masks.
- Status and clear fields such as `*_OCCURRED`, `*_CLEAR`, `*_PENDING`, and `*_STATUS` may have hardware-specific read/write semantics not visible in this chunk.

Study notes: read these macros by grouping on the address-block comments first, then by instance suffix. For each register, pair every `__SHIFT` with its corresponding `_MASK`; single-bit fields usually have power-of-two masks, while packed fields show their width directly, such as `0xFFFF0000L` for 16-bit high-half values. The most operationally important areas in this chunk are DP stream/packet scheduling, ALPM power-state control, MPCC blend routing, and OGAM/gamut programming.
