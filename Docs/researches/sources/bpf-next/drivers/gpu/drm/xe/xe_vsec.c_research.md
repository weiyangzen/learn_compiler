# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_vsec.c

Source group: `group-001845-2ee48e6680d9`
Grouped report: `Docs/researches/groups/group-001845-2ee48e6680d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vsec.c`
Purpose: registers Intel VSEC capabilities for supported Xe platforms and provides PMT telemetry reads for Battlemage-specific GUID-decoded regions.

Important symbols/configuration: static VSEC headers for BMG telemetry/crashlog, `xe_guid_decode()`, `xe_pmt_telem_read()`, `xe_vsec_init()`, and the `xe_pmt_cb` callback table. The GUID bitfield decoding selects record/capability and remapper offset.

Dependencies: Linux `intel_vsec` auxiliary framework, PCI/device plumbing, Xe MMIO base, runtime PM, and SoC remapper hooks (`xe->soc_remapper.set_telem_region`).

Integration role: bridges Xe device internals into the generic Intel VSEC/PMT ecosystem so external consumers can read telemetry/crashlog spaces using standardized plumbing.

Risks: currently platform-specific to BMG; unsupported GUID/device combinations fail early. Telemetry reads require runtime PM to be active and a configured remapper callback. The GUID decode logic is easy to break if future PMT layouts diverge.

Study notes: focus on `xe_guid_decode()` and `xe_pmt_telem_read()`. The VSEC registration path itself is straightforward once platform selection succeeds.
