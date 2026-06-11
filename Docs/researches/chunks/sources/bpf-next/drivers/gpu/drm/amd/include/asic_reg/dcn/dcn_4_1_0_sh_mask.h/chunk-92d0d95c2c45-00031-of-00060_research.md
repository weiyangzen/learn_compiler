## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 ASIC register bitfield header. It defines C preprocessor constants for register field shifts and masks, mainly for `DPCSSYS_CR0_RAWLANE{0,1,2,3}` digital PCS/PMA/FSM/IRQ blocks. The visible content is data-only: no functions, types, control flow, includes, or build logic.

Important symbols are the repeated `__SHIFT` and `_MASK` macro pairs. They describe 16-bit register layouts for lane TX/RX override inputs and outputs, PCS/PMA interface signals, adaptation/calibration controls, FSM debug/status registers, and IRQ status/clear/mask registers. Common fields include `PSTATE`, `LPD`, `WIDTH`, `RATE`, `RESET`, `REQ`, `ACK`, `MPLL_EN`, `MPLLA/MPLLB`, `ADAPT_*`, `RX_LOS_*`, loopback enables, data-enable overrides, and reserved bit ranges. Masks use `L` suffix constants such as `0x0001L`, `0x00F0L`, and `0xFFFCL`.

Dependencies are implicit: this header is intended to be consumed by AMD DRM/DCN register access code that composes and extracts MMIO register values using these masks and shifts. It likely pairs with an address header for the same register block, but that pairing is not visible in this chunk.

Integration role is ABI/binary-tooling relevant because these constants encode hardware register bit positions. Driver code depending on them must preserve exact masks and shifts to program display PHY lanes correctly. The lane blocks are highly repetitive: lane 1 and lane 2 definitions mirror each other across PCS, FSM, IRQ, PMA, TX control, and RX control groups; lane 3 begins near the end of the chunk.

Risks are mostly mechanical correctness risks. A wrong mask or shift can silently alter unrelated reserved/control bits in hardware registers. Reserved fields are explicitly named and masked, so read-modify-write users should avoid writing arbitrary values into them. The chunk starts mid-file and ends mid-symbol (`//DPCSSYS_CR0_`), so completeness cannot be assessed here. Because the macros are repetitive across lanes, copy-generation errors would be hard to spot manually without comparing against the authoritative register spec.

Study notes: treat this file as register metadata, not logic. Group symbols by prefix: `PCS_XF` covers PCS-facing TX/RX controls and status, `PMA_XF` covers PMA-facing lane/supervisor/TX/RX controls, `FSM` covers calibration and debug state, `IRQ_CTL` covers per-lane interrupt latches, clears, and masks, while `TX_CTL`/`RX_CTL` configure lane-side FSM timing and observation controls.
