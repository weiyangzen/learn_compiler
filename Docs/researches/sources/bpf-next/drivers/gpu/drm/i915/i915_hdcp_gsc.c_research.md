# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_hdcp_gsc.c

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_hdcp_gsc.c`
Purpose and integration: display-side HDCP-over-GSC transport backend exposed through `i915_display_hdcp_interface`. It allocates a GGTT-pinned message buffer, formats GSC HECI headers, submits commands to media GT GSC firmware, and copies replies back to display HDCP callers.

Important symbols/config: `intel_hdcp_gsc_check_status()` validates that media GT GSC firmware is running; `intel_hdcp_gsc_initialize_message()` allocates a 2-page shmem object, maps it, pins a VMA, and splits it into input/output pages; `intel_gsc_send_sync()` wraps `intel_gsc_uc_heci_cmd_submit_packet()` and validates header markers/status/pending replies; `intel_hdcp_gsc_msg_send()` emits MTL headers, retries up to 20 times on `GSC_OUTFLAG_MSG_PENDING`, and copies reply payloads.

Risks and study notes: this path depends on `media_gt`, `intel_uc_uses_gsc_uc()`, and coherent GGTT access. It uses raw pointer arithmetic on mapped pages and assumes one-page maximum payloads minus header. Reply-size handling is permissive: it warns on mismatch but still copies `msg_out_len`. This is a boundary file between display HDCP logic and GT/GSC firmware plumbing.
