# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pipe_crc_regs.h

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pipe_crc_regs.h`
- Purpose: register/bitfield definitions for CRC control, expected values, and result capture across generations.
- Important symbols/config: `PIPE_CRC_CTL()`, source masks for SKL/IVB/ILK/VLV/I9XX, expected CRC registers, result registers, generation-specific aliases (`PIPE_CRC_EXP_*`, `PIPE_CRC_RES_*`).
- Dependencies: MMIO helper macros.
- Integration role: low-level ABI header used by CRC programming and capture paths.
- Risks/study notes: many aliases are generation-specific; careful review is needed because several IVB macros in the shown file map `EXP_4/EXP_5` to the `_EXP_2_*` addresses, which looks suspicious and may be intentional aliasing or a copy/paste bug.
