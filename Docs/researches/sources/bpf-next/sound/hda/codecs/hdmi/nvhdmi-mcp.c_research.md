# Research: sources/bpf-next/sound/hda/codecs/hdmi/nvhdmi-mcp.c

Source group: `group-004221-cf0030041862`
Grouped report: `Docs/researches/groups/group-004221-cf0030041862_research.md`

## `sources/bpf-next/sound/hda/codecs/hdmi/nvhdmi-mcp.c`
Purpose: legacy Nvidia MCP67/MCP73/MCP77-era HDMI driver for hardware that does not fit the generic HDMI path, especially 8-channel stream fanout over multiple converter widgets.

Important symbols/configuration:
- Vendor verbs: `Nv_VERB_SET_Channel_Allocation`, `Nv_VERB_SET_Info_Frame_Checksum`, audio protection verbs.
- Static topology constants: `nvhdmi_master_con_nid_7x`, `nvhdmi_master_pin_nid_7x`, `nvhdmi_con_nids_7x[]`.
- Init sequences: `nvhdmi_basic_init_7x_2ch`, `nvhdmi_basic_init_7x_8ch`, applied by `nvhdmi_mcp_init()`.
- 8-channel path: `nvhdmi_8ch_7x_set_info_frame_parameters()`, `nvhdmi_8ch_7x_pcm_prepare()`, `nvhdmi_8ch_7x_pcm_close()`.
- Channel constraints via `hw_constraints_2_8_channels` / `hw_constraints_2_6_8_channels`.

Dependencies/integration:
- Builds on the “simple HDMI” helpers (`snd_hda_hdmi_simple_probe/build_*`), then overrides playback behavior and constraints for 8-channel variants.
- Uses `spec->multiout`, SPDIF state, and `get_cvt(spec, 0)` from common Realtek/HDA-style support code.

Risks:
- Heavily hard-coded node IDs and stream programming; portability is intentionally narrow.
- Multi-widget stream programming is easy to desynchronize, especially around SPDIF enable toggling.
- Vendor-id-based channel-map masks in `nvhdmi_mcp_build_controls()` encode device-specific assumptions that are not self-describing.

Study notes:
- This is a good contrast with `hdmi.c`: instead of dynamic discovery, it assumes a fixed old Nvidia hardware graph.
- The 8-channel path is mostly manual verb programming rather than generic ALSA HDMI policy.
