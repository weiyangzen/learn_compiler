# Research: sources/bpf-next/sound/soc/intel/boards/sof_sdw_common.h

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_sdw_common.h`
- Purpose: Shared constants and small context structures for generic SOF SoundWire machine drivers.
- Important symbols/config: Defines HDMI counts, CPU DAI limits, deprecated quirk bits, SSP-port/BT-offload bitfield helpers, and `struct intel_mc_ctx` carrying HDMI state plus per-link SDW pin indices.
- Dependencies/integration: Included by both `sof_sdw.c` and `sof_sdw_hdmi.c`; pulls in `sound/soc_sdw_utils.h` and `sof_hdmi_common.h`.
- Risks/study notes: Quirk bit assignments are part of the board-ID/DMI contract; deprecated bits remain reserved and logged, so old values still influence diagnostics.
