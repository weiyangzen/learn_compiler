# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_sbi.h

Source group: `group-001666-11c7e6d62aa6`
Grouped report: `Docs/researches/groups/group-001666-11c7e6d62aa6_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sbi.h`
- Purpose: declares the SBI access API and the destination enum.
- Important symbols/config: `enum intel_sbi_destination` distinguishes `SBI_ICLK` and `SBI_MPHY`; exported helpers cover lifecycle, explicit lock management, and raw 16-bit-register reads/writes.
- Dependencies and integration: included by display code needing serialized SBI access to clock/PHY-side registers.
- Risks and study notes: callers must understand that lock management is manual and that the public read/write wrappers are not error-reporting interfaces.
