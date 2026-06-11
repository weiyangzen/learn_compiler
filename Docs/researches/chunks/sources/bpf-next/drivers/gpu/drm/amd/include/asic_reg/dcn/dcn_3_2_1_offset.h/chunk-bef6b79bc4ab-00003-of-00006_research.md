## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`

Partial register-offset header for AMD DCN 3.2.1 display hardware. This chunk is a dense list of `#define` constants mapping symbolic register names to numeric MMIO/register offsets plus paired `_BASE_IDX` values.

Purpose:
- Provides register offset symbols for AMD DRM display code, especially MPC/MPCC color blocks, OPP output blocks, ABM backlight blocks, and related display pipeline units.
- The visible content is data-like ABI/hardware interface definition, not executable logic.

Important symbols/configuration:
- `regMPCC_OGAM1_*`, `regMPCC_OGAM2_*`, `regMPCC_OGAM3_*`: output gamma/gamut remap registers for MPCC OGAM instances. Includes LUT index/data/control, RAMA/RAMB region programming, RGB start/end/offset controls, and gamut remap coefficient registers.
- `regMPCC_MCM0_*` through `regMPCC_MCM3_*`: MCM shaper, 3D LUT, 1D LUT, RAMA/RAMB, and memory power control register offsets.
- `regMPC_OUT[0-3]_*`: output mux, denorm clamp/control, and output CSC coefficient/mode registers.
- `regABM0_*` through `regABM3_*`: adaptive backlight management/PWM, ambient/user/target/current backlight levels, ACE controls, luma statistics, histogram bins/results, and master lock registers.
- `regDPG[0-2]_*`, `regFMT[0-2]_*`, `regOPPBUF[0-1]_*`, `regOPP_PIPE[0-1]_*`, `regOPP_PIPE_CRC[0-1]_*`: output pixel processor pattern generator, formatter, output buffer, pipe control, and CRC registers.
- `_BASE_IDX` values are mostly `3` for MPC/MPCC/ABM blocks and `2` for OPP-related blocks in this chunk.

Dependencies:
- No includes or types are visible in this chunk; it only emits preprocessor constants.
- Consumers likely depend on exact macro names and values when building register tables or using AMD register access helpers elsewhere, but those call sites are not visible here.

Integration role:
- Acts as a hardware register map for generated or hand-written AMD display driver code.
- The address block comments group related registers by hardware instance and give visible base-address context, for example `dce_dc_mpc_mpcc_ogam2_dispdec` base `0x2f0`, `dce_dc_mpc_mpcc_mcm1_dispdec` base `0x240`, and OPP blocks with per-instance bases.
- The file is ABI/binary-tooling relevant because these offsets directly affect register reads/writes against GPU display hardware.

Risks:
- Any incorrect numeric offset, suffix, or `_BASE_IDX` can cause writes to the wrong hardware register.
- Repetitive macro families make copy/paste or generator drift hard to spot by review.
- The chunk begins mid-token/line with `0x178`, so this partial view cannot confirm surrounding context, include guards, license, or the preceding macro.
- Register families are instance-indexed by name, not by arrays or structures; consumers must keep instance selection consistent manually or through generated tables.

Study notes:
- Treat this file as generated hardware metadata, not business logic.
- Compare patterns across instances to detect anomalies: OGAM2 starts at `0x0164`, OGAM3 at `0x01c2`; MCM0 starts at `0x0453`, MCM1 at `0x04e3`, MCM2 at `0x0573`, MCM3 at `0x0603`.
- For driver debugging, focus on matching the symbolic register family to the display pipeline stage: MPCC color/gamut, MPC output CSC, ABM backlight/statistics, OPP formatter/buffer/CRC.
- Edits should be avoided unless sourced from the authoritative ASIC register database or generator output.
