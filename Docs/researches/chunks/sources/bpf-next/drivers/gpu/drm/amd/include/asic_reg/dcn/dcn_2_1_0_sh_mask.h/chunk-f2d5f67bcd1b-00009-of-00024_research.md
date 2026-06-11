## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`

Partial auto-generated register-field mask header for AMD DCN 2.1 display hardware. This chunk is entirely preprocessor definitions of `__SHIFT` and `__MASK` constants used to pack/unpack MMIO register bitfields. There is no executable logic here; its value is as a hardware/software ABI layer that other DRM/DC display code depends on for correct register programming.

Purpose and visible coverage:
- `CM3_*` blocks describe color-management/shaper and HDR 3D LUT programming surfaces:
  - `CM3_CM_SHAPER_RAMB_REGION_*` defines LUT region layout for many expansion regions, each pairing `LUT_OFFSET` and `NUM_SEGMENTS`.
  - `CM3_CM_MEM_PWR_CTRL2` and `CM3_CM_MEM_PWR_STATUS2` control/status shaper and HDR3DLUT SRAM power state.
  - `CM3_CM_3DLUT_*` covers LUT mode, index/data access, 30-bit mode, read/write control, and output normalization/offset/scale registers.
  - `CM3_CM_TEST_DEBUG_*` exposes raw debug index/data registers.
- `DC_PERFMON14_*` is a display performance-monitor block:
  - control registers select event source, increment mode, run-enable behavior, count-off behavior, interrupt enables, and readback selection.
  - state and counter value registers expose active state and low/high parts of captured counts.
- `MPCC0_*` through `MPCC7_*` are repeated definitions for multiple MPCC instances in the MPC pipe-combiner:
  - source selection (`TOP_SEL`, `BOT_SEL`, `OPP_ID`), blending and gain control (`MPCC_CONTROL`), stereo/motion settings (`SM_CONTROL`), update locking, power control, stall status, and datapath exception status.
- `MPC_*` at the global MPC level provides:
  - clock/reset, CRC capture, background color, host read throttling, pending/taken/update-ack state, vupdate lock coordination, output muxing, and per-output denorm/clamp controls.
- `MPCC_OGAM0_*`, `MPCC_OGAM1_*`, `MPCC_OGAM2_*` define per-MPCC output gamma LUT programming:
  - mode, LUT index/data RAM access, region start/slope/end controls, and extensive `RAMA`/`RAMB` region tables for piecewise transfer-curve setup.

Important symbols/configuration patterns:
- Naming is systematic: `<REGISTER>__<FIELD>__SHIFT` plus `<REGISTER>__<FIELD>_MASK`.
- Region tables are heavily replicated. Example pattern:
  - `*_REGION_n_m__...LUT_OFFSET`
  - `*_REGION_n_m__...NUM_SEGMENTS`
  This suggests hardware expects piecewise LUT/curve definitions split across many numbered regions.
- Common field widths visible in this chunk:
  - LUT offsets often use `0x000001FFL` / `0x01FF0000L` masks.
  - segment counts often use `0x00007000L` / `0x70000000L`.
  - many RAM/data paths expose 16-bit halves in one 32-bit register.
- Repetition across `MPCC0`..`MPCC7` and `MPCC_OGAM0`..`2` indicates code using this header likely abstracts per-instance base addresses elsewhere and reuses these field macros uniformly.

Dependencies and integration role:
- This header depends on companion register-address headers and driver code that actually reads/writes registers; on its own it only names bit positions.
- It is integration-critical for:
  - display color pipeline setup,
  - 3D LUT / shaper / OGAM programming,
  - MPC/MPCC routing and blending,
  - performance counter configuration,
  - power-gating and update-lock sequencing.
- Because these macros encode hardware layout, they effectively form part of the kernel-to-ASIC contract for DCN 2.1.

Risks:
- High copy/paste risk: long repeated blocks mean a single wrong suffix, instance number, or mask could silently program the wrong field.
- Bitfield misuse risk: callers must apply `SHIFT` and `MASK` consistently; using a mask from one instance/block with another would compile cleanly but misprogram hardware.
- Power/update-lock sequencing is sensitive: fields like `*_MEM_PWR_*`, `*_UPDATE_LOCK_*`, and `*_CONFIG_STATUS*` imply ordering requirements enforced elsewhere; this file does not express those constraints.
- As a generated header, manual edits would be fragile unless the generation source is also updated.

Study notes:
- Treat this file as a register dictionary, not design documentation.
- Best way to study it is by block:
  1. CM/shaper/HDR LUT programming.
  2. PERFMON control/readback.
  3. MPCC per-instance blending/status.
  4. MPC global coordination/update flow.
  5. MPCC OGAM LUT geometry.
- When reading call sites, map writes back to these macros to infer hardware intent: mode select, RAM select, config-status polling, then data/index streaming is a recurring pattern visible from the register families alone.
- Since this is only a chunk, conclusions should stay local to the exposed blocks; the full header likely contains many more address blocks and related field groups.
