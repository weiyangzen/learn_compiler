# Research: sources/bpf-next/drivers/platform/x86/intel_ips.h

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/intel_ips.h`
Purpose: tiny public header exporting the single cross-driver hook `ips_link_to_i915_driver()`. Integration role: lets i915 notify IPS after late load so IPS can retry symbol acquisition and re-enable GPU turbo support. Study notes: this header is ABI-relevant because it is the only explicit contract between IPS and another driver in this subset.
