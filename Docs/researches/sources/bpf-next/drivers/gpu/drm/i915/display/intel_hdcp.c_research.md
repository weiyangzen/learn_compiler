# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp.c

Source group: `group-001662-7da9d058e519`
Grouped report: `Docs/researches/groups/group-001662-7da9d058e519_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp.c`
- Purpose: core i915 HDCP controller for both HDCP 1.4 and 2.2 across HDMI, DP, and DP MST. It owns capability detection, authentication, encryption enable/disable, link integrity polling, connector property state, debugfs hooks, and firmware-component binding.
- Important symbols/configuration: `USE_HDCP_GSC()` selects GSC-backed HDCP2 on display version >= 14; `KEY_LOAD_TRIES` and `HDCP2_LC_RETRY_CNT` bound retry behavior; `_intel_hdcp_enable()`, `intel_hdcp1_enable()`, `_intel_hdcp2_enable()`, `intel_hdcp_disable()`, `intel_hdcp_check_link()`, and `intel_hdcp2_check_link()` are the main lifecycle paths. DP MST stream handling is built around `intel_hdcp_prepare_streams()`, `intel_hdcp_required_content_stream()`, `hdcp->seq_num_m`, `hdcp->seq_num_v`, and `dig_port->hdcp.port_data`.
- Dependencies: hardware MMIO/register helpers (`intel_de_*`, `intel_hdcp_regs.h`), DRM HDCP helpers/revocation checks, display power/runtime PM, MST topology state, bus-specific callbacks via `struct intel_hdcp_shim`, and HDCP2 firmware services via `struct i915_hdcp_arbiter` or GSC wrappers.
- Integration role: sits between connector atomic state/UAPI content protection property and transport-specific implementations. HDMI/DP code supply the shim; firmware or GSC supply HDCP2 cryptographic/session operations; periodic workqueues and CP_IRQ feed reauthentication/topology handling.
- Risks and study notes: heavy lock/workqueue interaction (`hdcp->mutex`, `dig_port->hdcp.mutex`, `display->hdcp.hdcp_mutex`) makes ordering important; MST shares auth state and stream counters across connectors on one port; HDCP1 SHA-1/V' validation code is register-layout sensitive and easy to regress; fallback policy prefers HDCP2.2 unless forced or content type forbids HDCP1.4 fallback; cleanup deliberately avoids canceling `prop_work` under connection mutex assumptions.
