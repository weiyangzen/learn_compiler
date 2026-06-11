# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_hdcp.c

Source group: `group-001658-66e15b8b3ed4`
Grouped report: `Docs/researches/groups/group-001658-66e15b8b3ed4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_hdcp.c`
- Purpose: implements DisplayPort HDCP 1.4 and HDCP 2.2 transport/shim logic for both SST and MST connectors.
- Important symbols/config:
  - HDCP 1.x AUX helpers: `intel_dp_hdcp_write_an_aksv`, `read_bksv`, `read_bstatus`, `read_ri_prime`, `read_ksv_fifo`, `read_v_prime_part`.
  - HDCP 2.2 message table `hdcp2_dp_msg_data[]` maps message IDs to DPCD offsets and timing behavior.
  - Shim tables: `intel_dp_hdcp_shim` and `intel_dp_mst_hdcp_shim`.
  - Entry point: `intel_dp_hdcp_init()`.
- Dependencies:
  - DRM DP/HDCP helpers, MST helpers, wait queues/atomics in `struct intel_hdcp`, DDI register programming helpers, HDCP register macros.
  - AUX/DPCD transport is the only visible wire protocol here.
- Integration role:
  - Adapts generic Intel HDCP state machine code to DP-specific read/write semantics.
  - For MST, adds stream encryption/select handling and remote capability queries through per-port AUX.
  - Skips eDP in `intel_dp_hdcp_init()`.
- Risks:
  - Timing-sensitive code mixes CP_IRQ waits, fixed delays, and per-message read deadlines; marginal sinks can fail intermittently.
  - HDCP 2.2 receive path truncates/reshapes message sizes dynamically for receiver ID lists, so offset/length mistakes would corrupt authentication.
  - `intel_dp_hdcp_toggle_signalling()` is a no-op for SST DP; callers must rely on other hooks for actual stream encryption state.
- Study notes:
  - The shim tables are the quickest way to understand what the common HDCP core expects from transport backends.
  - The `*_get_capability()` split between local SST and remote MST port AUX is important.
