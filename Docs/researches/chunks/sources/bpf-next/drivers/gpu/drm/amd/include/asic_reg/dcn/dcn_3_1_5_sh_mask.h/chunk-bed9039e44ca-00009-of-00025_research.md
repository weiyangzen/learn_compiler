## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

Partial auto-generated register-definition header for AMD DCN 3.1.5 display hardware. This chunk is entirely preprocessor metadata: `__SHIFT` and `__MASK` constants used to pack/unpack bitfields in MMIO registers. It does not implement behavior itself; its role is to support low-level DRM/DC display code that reads/writes hardware registers through companion offset/address headers and register access helpers.

Visible content is organized by `addressBlock` comments, which are the main structural cue:
- `CM3_*`: color-management/shaper/HDR blocks, especially shaper RAM region programming, memory power state, and `CM_3DLUT_*` mode/index/data/read-write control. The repeated `REGION_0_1` through `REGION_32_33` macros show a table-driven LUT segmentation scheme with per-region LUT offsets and segment counts.
- `DPP_TOP3_*`: DPP instance 3 top-level clock/reset/CRC/host-read controls. Important symbols include `DPP_TOP3_DPP_CONTROL`, `DPP_TOP3_DPP_SOFT_RESET`, and `DPP_TOP3_DPP_CRC_CTRL`, which imply runtime control over clock gating, soft reset, and CRC capture source/format.
- `DC_PERFMON14_*` and `DC_PERFMON15_*`: two performance monitor blocks with event selection, counter control, interrupt status/ack, and high/low counter value registers. These macros matter for tooling or driver debug paths that sample hardware events.
- `MPCC0_*` through `MPCC3_*`: per-compositor-channel registers for top/bottom source selection, blending mode, stereoscopic mode, gains, background color, memory power, and status. The duplication across instances strongly suggests identical hardware replicated per pipeline.
- `MPC_*`: global Multi-Plane Compositor config, CRC, perf event enable, pending-update status, vupdate lock sets, and DWB mux selection. These are integration points for atomic update sequencing and synchronization.
- `MPCC_OGAM0_*`, `MPCC_OGAM1_*`, `MPCC_OGAM2_*`: per-MPCC output-gamma/gamut-remap programming. Important clusters are `*_OGAM_CONTROL`, LUT index/data/control, `RAMA_*` and `RAMB_*` region programming, offsets, and gamut remap coefficient matrices (`C11`..`C34` for A/B banks). The chunk ends inside `MPCC_OGAM2`, so this view is incomplete.

Dependencies are implicit rather than textual in this chunk: code using these macros must already know the register addresses, target IP instance, and required write sequencing. The naming pattern `REGISTER__FIELD__SHIFT/MASK` is intended for helper macros/functions that compose a register value via bit shifts and masks. The `addressBlock` names also imply coupling to ASIC register offset tables generated from the same hardware description source.

Main risks in this file are integration risks rather than logic bugs:
- Instance confusion: many blocks differ only by suffix (`DPP_TOP3`, `MPCC0`..`3`, `OGAM0`..`2`), so using the wrong macro family would silently program the wrong hardware block.
- Table programming errors: the repeated `REGION_n_m` layouts and LUT offset/segment fields are susceptible to off-by-one or bank-selection mistakes in caller code.
- Mode/format coupling: `CM_3DLUT_*`, OGAM LUT control, and gamut remap mode/format fields likely require coordinated programming elsewhere; this header does not encode those constraints.
- Power/reset sequencing: `*_MEM_PWR_*`, clock gate, and soft reset fields expose hardware state transitions that are easy to misuse without surrounding sequencing logic.
- Partial-chunk limitation: the file is truncated mid-definition, so any conclusions about completeness of OGAM2 or later blocks should be avoided.

Study notes:
- Treat this as generated ABI surface for the ASIC, not hand-maintained business logic.
- Learn the naming convention first: register name, then field name, then either `SHIFT` or `MASK`.
- The repeated A/B bank and RAMA/RAMB patterns likely support double-buffered or banked LUT programming.
- `CURRENT` fields in mode registers are useful clues that hardware exposes both requested mode and latched/current mode.
