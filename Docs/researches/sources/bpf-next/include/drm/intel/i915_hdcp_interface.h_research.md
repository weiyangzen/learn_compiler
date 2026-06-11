# Research: sources/bpf-next/include/drm/intel/i915_hdcp_interface.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/i915_hdcp_interface.h`
Large HDCP firmware interface header defining port/protocol enums, per-port session state (`hdcp_port_data`), provider ops (`i915_hdcp_ops`), arbiter state, firmware status codes, command IDs, and many packed HECI message structs. It depends on `drm_hdcp.h`, device/mutex types, and numerous HDCP wire-size constants, and integrates as the ABI between i915 and either MEI/GSC HDCP service implementations; major risks are strict packed-wire compatibility, mixed endianness (`__be16 k` inside otherwise LE-oriented packets), and subtle session-sequencing/state-machine errors (`seq_num_m`, repeater flows, enable/close ordering).
