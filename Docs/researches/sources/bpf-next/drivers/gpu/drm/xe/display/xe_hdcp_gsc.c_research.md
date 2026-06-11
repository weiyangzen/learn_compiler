# Research: sources/bpf-next/drivers/gpu/drm/xe/display/xe_hdcp_gsc.c

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_hdcp_gsc.c`
Implements the display HDCP-over-GSC transport on xe. Important logic includes GSC readiness checks against media GT firmware/proxy state, two-page shared BO allocation for in/out messages, GSC packet submission via `xe_gsc_pkt_submit_kernel()`, header emission/parsing, retry-on-pending with up to 20 sleeps, and interface export through `xe_display_hdcp_interface`; dependencies include GSC proxy/submit helpers, BO mapping, PM/forcewake, and HDCP/GSC ABI headers. Integration role is the xe backend for shared display HDCP2.x code; risks are media-GT availability assumptions, the fixed two-page buffer model, and the retry loop’s latency/error behavior.
