# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp_gsc_message.c

Source group: `group-001662-7da9d058e519`
Grouped report: `Docs/researches/groups/group-001662-7da9d058e519_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp_gsc_message.c`
- Purpose: implements the HDCP2 arbiter operations using GSC firmware message exchange instead of the MEI component path.
- Important symbols/configuration: each helper builds a `wired_cmd_*` request/response pair, fills generic header fields (`api_version`, `command_id`, `buffer_len`), copies `hdcp_port_data` addressing (`port_type`, `hdcp_ddi`, `hdcp_transcoder`, `protocol`), and calls `intel_parent_hdcp_gsc_msg_send()`. The `gsc_hdcp_ops` table provides session init, cert verification, locality check, session key generation, repeater validation, stream auth, enable auth, and close session.
- Dependencies: `drm/intel/i915_hdcp_interface.h` for firmware ABI structs/constants, `intel_parent.h` for GSC transport/context allocation, and `display->hdcp.gsc_context` / `display->hdcp.arbiter` storage managed under `display->hdcp.hdcp_mutex`.
- Integration role: `intel_hdcp_gsc_init()` allocates an `i915_hdcp_arbiter`, attaches `gsc_hdcp_ops`, and makes HDCP2 flows in `intel_hdcp.c` use GSC transparently on newer platforms; `intel_hdcp_gsc_fini()` tears that path down.
- Risks and study notes: this code is ABI-sensitive to firmware struct sizes and field packing; most failures collapse to `-EIO` on non-success status, so debugging depends on firmware status logging; `intel_hdcp_gsc_verify_mprime()` dynamically sizes a variable-length request from `data->k`, making stream-count correctness critical.
