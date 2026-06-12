# Chunk Research: chunk_b0108ade4f76_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`
Line range: 5244-7778

## Scope

This chunk is a middle slice of the DCN 2.0 register-offset header for AMDGPU display hardware. It contains preprocessor constants only: one macro for each memory-mapped register offset and, normally, a companion `<register>_BASE_IDX` macro. There are no functions, types, structs, executable statements, or conditional compilation blocks in the requested range.

The range starts inside the `dce_dc_dpp1_dispdec_cm_dispdec` address block, at the CM1 shaper RAM A controls, and ends inside the `dce_dc_mpc_mpcc_ogam6_dispdec` address block, at `mmMPCC_OGAM6_MPCC_OGAM_RAMA_REGION_24_25`. Within the visible range there are 2,419 `#define` lines: 1,210 register-offset macros and 1,209 `_BASE_IDX` macros. The off-by-one is caused by the final line defining an offset whose companion `_BASE_IDX` macro falls after this chunk.

## APIs And Data Defined

- The chunk defines C preprocessor names consumed as register identifiers by the AMD display driver register-access layer.
- Each register macro maps a symbolic hardware register name to a 16-bit-style hexadecimal offset such as `0x0f1b` or `0x1550`.
- Companion `_BASE_IDX` macros are all `2` in this range. These identify the register base/index space used by generated register-access helpers.
- The first visible macro is `mmCM1_CM_SHAPER_RAMA_START_CNTL_B` at offset `0x0f1b`.
- The last visible macro is `mmMPCC_OGAM6_MPCC_OGAM_RAMA_REGION_24_25` at offset `0x1550`; its `_BASE_IDX` line is outside the requested range.

Major visible register families are:

- CM1 color-management tail: shaper RAM A/B controls, shaper regions, CM memory power status/control, 3D LUT index/data/control, output offsets, and CM test-debug registers.
- DPP1/DPP2/DPP3 performance monitors: `DC_PERFMON14`, `DC_PERFMON15`, and `DC_PERFMON16` counter control, state, current value, high, and low registers.
- DPP2 and DPP3 top/converter/scaler/color blocks: `DPP_TOP2/3`, `CNVC_CFG2/3`, `CNVC_CUR2/3`, `DSCL2/3`, and `CM2/3`.
- MPC composition blocks: `MPCC0` through `MPCC7`, the shared `MPC` configuration/status/update-lock/output-denorm registers, and output gamma blocks `MPCC_OGAM0` through the visible first half of `MPCC_OGAM6`.

## Address Blocks

The visible address-block comments segment the macros into generated hardware blocks:

- Lines 5244-5361 continue `dce_dc_dpp1_dispdec_cm_dispdec` from a prior chunk and contain 59 visible register offsets.
- Lines 5364-5385: `dce_dc_dpp1_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, base address `0x3e3c`, 9 register offsets.
- Lines 5386-5937 cover DPP2 top, CNVC config/cursor, DSCL, CM, and perfmon blocks. The largest part is `dce_dc_dpp2_dispdec_cm_dispdec` with 208 register offsets.
- Lines 5960-6533 repeat the same DPP3 top, CNVC, DSCL, CM, and perfmon structure. `dce_dc_dpp3_dispdec_cm_dispdec` also has 208 register offsets.
- Lines 6534-6805 define `MPCC0` through `MPCC7`; each MPCC instance exposes 15 visible register offsets.
- Lines 6806-6951 define shared MPC configuration/status/output registers, including clock, CRC, output mux/denorm, pending/update status, and vupdate lock sets.
- Lines 6952-7719 define complete `MPCC_OGAM0` through `MPCC_OGAM5` blocks, each with 62 visible register offsets.
- Lines 7720-7778 begin `MPCC_OGAM6`, showing mode, LUT access, RAM A start/slope/end controls, and RAM A regions through `24_25`.

## Control Flow

There is no direct control flow in this chunk. The macros become compile-time constants when included by other AMDGPU DCN code. Runtime control flow appears in consumers that select a DPP, CM, DSCL, MPCC, MPC, or OGAM instance, then pass these symbolic offsets to register read/write/update helpers.

The repeated instance numbering implies the consuming control flow is table-driven or macro-generated elsewhere: code can map a display pipe or MPCC index to the corresponding `mmCM2_*`, `mmCM3_*`, `mmMPCCn_*`, or `mmMPCC_OGAMn_*` constant set. This chunk itself provides only the address constants required for those operations.

## State And Data Effects

- The header defines no storage and mutates no state by itself.
- The constants address stateful display hardware registers. Consumers can use them to configure color conversion, de-gamma/blend-gamma/shaper/3D-LUT paths, scaler behavior, cursor conversion, MPC composition, output denormalization, performance counters, memory power controls, CRCs, and debug/status reads.
- Offsets are mostly monotonically increasing, but intentional gaps appear at address-block boundaries and at reserved or omitted register slots. Examples include the transition from CM1 test-debug data `0x0f55` to `DC_PERFMON14` `0x0f8f`, DPP2 DSCL `0x0fe1` to CM2 `0x0ff0`, and MPC output denorm `0x139c` to OGAM0 `0x13ae`.
- All visible `_BASE_IDX` values are `2`, so cross-base access correctness depends on consumers preserving that base index alongside the offset.

## Dependencies

- This file is a generated ASIC register-offset include under the Linux AMDGPU DRM tree. It depends on matching generated mask/shift headers and driver register lists that use the same symbolic names.
- The names are consumed by DCN 2.0 display code through AMD register-access macros or tables, rather than through normal C symbol linkage.
- Correct use depends on external hardware documentation or generation metadata for the `addressBlock` base addresses and for the meaning of each bit field. This offset header does not define masks, shifts, reset values, or legal field values.
- CM and OGAM register groups depend on paired LUT access protocols outside this chunk: index/data registers, RAM A/B selection, region controls, start/end controls, and memory power controls must be sequenced correctly by consumers.
- Performance monitor and CRC registers depend on external code to arm counters, select events, read latched values, and handle wrap or status semantics.

## Risks And Invariants

- The range is not syntactically or semantically standalone as a hardware block. It starts mid-block in CM1 and ends mid-block in OGAM6.
- Register macro pairs are an important invariant. Every visible offset macro should have a matching `<name>_BASE_IDX` macro with value `2`; the only visible exception is the final offset at line 7778 because the chunk ends before its companion line.
- Positional and naming consistency across replicated instances is critical. DPP2 and DPP3 CM/DSCL/CNVC patterns, `MPCC0` through `MPCC7`, and `MPCC_OGAM0` through `MPCC_OGAM6` are likely generated from repeated hardware instances. A typo or shifted offset in one instance can silently route a register access to the wrong hardware register.
- Intentional address gaps must not be normalized away by tooling. They may represent reserved addresses, registers omitted from this header, or transitions between hardware blocks.
- These constants are low-level hardware ABI. Renaming, deleting, or changing an offset can break compile-time register tables or cause runtime display corruption, incorrect color output, failed cursor/scaler programming, bad composition routing, or invalid perf/debug reads.
- Manual edits are high risk unless regenerated from the authoritative ASIC register source and checked against sibling mask/shift files.

## Unresolved Cross-Chunk References

- The start of `dce_dc_dpp1_dispdec_cm_dispdec` and the CM1 shaper setup immediately before `mmCM1_CM_SHAPER_RAMA_START_CNTL_B` are in the previous chunk.
- The remainder of `dce_dc_mpc_mpcc_ogam6_dispdec`, including the `_BASE_IDX` for `mmMPCC_OGAM6_MPCC_OGAM_RAMA_REGION_24_25`, later RAM A regions, RAM B controls, and following OGAM instances, is in the next chunk.
- Bit masks, field shifts, reset values, and field-level semantics for all registers are defined outside this offset header, likely in companion generated include files.
- Runtime users that program CM, DSCL, CNVC, MPC, MPCC, OGAM, perfmon, and CRC registers are outside this chunk and must be inspected to confirm sequencing, locking, and pipe/instance selection.
- The generator or authoritative register database that produced these offsets is not visible in this range.
