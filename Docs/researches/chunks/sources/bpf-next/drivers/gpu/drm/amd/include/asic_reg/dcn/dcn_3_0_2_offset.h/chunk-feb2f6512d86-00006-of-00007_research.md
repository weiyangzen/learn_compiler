## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`

Partial register-offset header for AMD DCN 3.0.2 display hardware. This chunk is declarative only: it assigns numeric offsets to memory-mapped (`mm...`) and indexed/indirect (`ix...`) registers, grouped by `addressBlock` comments that name hardware IP blocks and per-instance base addresses.

**Purpose**
- Defines the software-visible register map for several display/audio sub-blocks.
- Acts as an ASIC-specific hardware contract layer for low-level driver code that reads/writes registers by symbolic name instead of hard-coded literals.
- This chunk starts in the middle of `MPCC_OGAM1` and ends in the middle of `AZF0ENDPOINT1`, so both edge blocks are incomplete in this view.

**Important symbols / configuration patterns**
- `mm...` macros: direct register offsets, almost always paired with `..._BASE_IDX` macros. In this chunk most display-path registers use `BASE_IDX 3`.
- `ix...` macros: indexed register addresses for VGA/Azalia/HDA-style indirect access blocks.
- `addressBlock` comments identify logical IPs and instance-local base addresses, for example:
  - `dce_dc_mpc_mpcc_ogam{2,3,4}_dispdec`: per-pipe output gamma blocks with LUT control/data, piecewise-linear region programming (`RAMA_*`, `RAMB_*`), and gamut remap coefficient matrices (`C11_C12_A` etc.).
  - `dce_dc_mpc_mpc_cfg_dispdec`: MPC global control/status, CRC, pending-status, vupdate lock sets, DWB mux.
  - `dce_dc_mpc_mpc_ocsc_dispdec`: output muxing, denorm/clamp, and per-output CSC matrices for outputs 0..4.
  - `dce_dc_mpc_mpc_rmu_dispdec`: RMU shaper and 3D LUT programming for RMU instances 0..2.
  - `dce_dc_opp_abm{0..4}_dispdec`: adaptive backlight management registers, histogram/light-sensor stats, ACE thresholds, PWM control.
  - HDA/Azalia/VGA blocks: controller/endpoints, codec verb/index spaces, stream stats, legacy VGA sequencer/CRT/graphics/attribute indices.
- Repetition is highly structured:
  - Per-instance duplication (`OGAM2/3/4`, `OUT0..4`, `RMU0..2`, `ABM0..4`, `AZF0STREAM0..15`).
  - Coefficient/register-bank naming encodes matrix elements and LUT segment ranges rather than semantics in code.

**Dependencies**
- Intended to be consumed by ASIC-specific DRM/AMDGPU display code, likely together with companion mask/shift/field-definition headers for the same IP/version.
- Depends on surrounding driver infrastructure for register access primitives; this file itself provides no access logic, validation, or types.

**Integration role**
- Sits at the bottom of the display stack as generated/binary-tooling-relevant data.
- Bridges higher-level color pipeline, MPC, ABM, audio, and perfmon code to exact hardware offsets.
- Because the names map 1:1 to hardware programming guides, they are effectively ABI-like within the driver: any mismatch here propagates directly into wrong register access.

**Risks**
- No type safety or dimensional checks: easy to program the wrong instance or wrong color channel because names differ only by small suffixes.
- `BASE_IDX` comments/macros are metadata only; callers must still select the correct register aperture/base externally.
- Some offsets intentionally alias multiple logical views at the same address, especially in Azalia/HDA blocks (`CORB_*`, `RIRB_*`, immediate command interface). Misunderstanding these overlays can cause incorrect access semantics.
- The dense repeated tables make copy/paste or off-by-one bugs hard to spot when adding per-instance support.
- Since this chunk is partial, any conclusions about full block coverage or instance count should be treated as incomplete.

**Study notes**
- Read by block, not linearly. The `addressBlock` comments are the real structure.
- Treat suffixes as encodings:
  - `RAMA/RAMB`: two register banks for piecewise-linear LUT/curve segments.
  - `REGION_0_1`, `2_3`, ...: packed control for adjacent LUT regions.
  - `C11_C12_A` etc.: packed CSC/gamut-remap matrix coefficients.
  - `OUT0..4`, `RMU0..2`, `ABM0..4`, `STREAM0..15`: hardware instance replication.
- For reverse-mapping behavior, pair this file with the corresponding field-definition header and the call sites that issue register writes; this file alone only answers “where,” not “how” or “when.”
