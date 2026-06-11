# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_sdvo_regs.h

Source group: `group-001667-7de8329cb638`
Grouped report: `Docs/researches/groups/group-001667-7de8329cb638_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sdvo_regs.h`
- Purpose: SDVO protocol/register ABI definition header. It describes SDVO output flags, command opcodes, I2C register numbers, status codes, and packed request/response structs shared with the SDVO device firmware.
- Important symbols/configuration:
  - Output flags: `SDVO_OUTPUT_*`.
  - Capability/timing structs: `intel_sdvo_caps`, `intel_sdvo_dtd`, `intel_sdvo_pixel_clock_range`, `intel_sdvo_preferred_input_timing_args`.
  - I2C protocol registers: `SDVO_I2C_ARG_*`, `SDVO_I2C_OPCODE`, `SDVO_I2C_CMD_STATUS`, `SDVO_I2C_RETURN_*`.
  - Command space: device caps, active outputs, target input/output, timing ops, TV format/enhancement ops, power ops, HDMI/audio/HBUF ops.
  - HDMI/ELD/infoframe related flags: `SDVO_CMD_SET_ENCODE`, `SDVO_CMD_SET_AUDIO_STAT`, `SDVO_HBUF_INDEX_*`, `SDVO_HBUF_TX_*`.
- Dependencies: Linux fixed-width types and compiler packing annotations.
- Integration role: this is the binary contract that `intel_sdvo.c` serializes over I2C; field sizes and values must match hardware documentation exactly.
- Risks:
  - Heavy use of packed C bitfields for hardware protocol data can be brittle across endianness/compiler-layout assumptions.
  - Numerous magic numeric opcodes and fixed-size comments mean accidental renumbering or structure drift would be catastrophic.
  - There are visible naming inconsistencies/typos like `SDVO_DTD_SDVO_FLAS`, which make searchability and audit harder.
- Study notes:
  - Treat this as ABI, not ordinary internal structs.
  - The header reveals why the C file uses many `BUILD_BUG_ON()` checks before issuing commands.
