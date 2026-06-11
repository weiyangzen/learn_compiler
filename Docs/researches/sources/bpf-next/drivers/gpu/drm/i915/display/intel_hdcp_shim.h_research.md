# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp_shim.h

Source group: `group-001662-7da9d058e519`
Grouped report: `Docs/researches/groups/group-001662-7da9d058e519_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp_shim.h`
- Purpose: defines the transport-adaptation vtable between generic HDCP logic and bus-specific receiver access rules.
- Important symbols/configuration: `enum check_link_response` distinguishes protected/topology-change/integrity-failure/reauth; `struct intel_hdcp_shim` contains HDCP1 receiver I/O hooks, signalling toggles, MST stream-encryption hooks, HDCP2 message read/write hooks, stream type configuration, 2.2 link checks, and optional remote capability query. `protocol` records the wired protocol for firmware APIs.
- Dependencies: includes `drm/intel/i915_hdcp_interface.h` for HDCP2 protocol types and message structures; referenced heavily from `intel_hdcp.c`.
- Integration role: HDMI and DP implementations instantiate one shim each so the core code can stay transport-agnostic while still handling DDC vs AUX differences, register naming differences, and MST stream encryption specifics.
- Risks and study notes: many callbacks are optional and the core branches on presence; incorrect shim semantics can produce failures that look like generic auth problems; the large comment block is useful orientation for why receiver access differs across HDMI and DP.
