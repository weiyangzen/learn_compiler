# Research: sources/bpf-next/drivers/platform/x86/intel/pmt/Kconfig

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmt/Kconfig`
Purpose: Build-time configuration for Intel Platform Monitoring Technology drivers.

Important symbols/configuration:
- `INTEL_PMT_CLASS`: base class driver.
- `INTEL_PMT_TELEMETRY`: telemetry access driver; depends on `INTEL_VSEC`, selects discovery and class.
- `INTEL_PMT_CRASHLOG`: crashlog driver.
- `INTEL_PMT_DISCOVERY`: discovery driver.
- `INTEL_PMT_KUNIT_TEST`: KUnit suite for discovery/telemetry-related behavior.

Dependencies:
- All PMT features depend on `INTEL_VSEC`; KUnit test also depends on `KUNIT`.

Integration role:
- Controls whether PMC code can use PMT telemetry infrastructure at build time, since PMC files include `../pmt/telemetry.h` and import PMT namespaces.

Risks:
- Help text has a typo: “Platform Monitory Technology” under telemetry.
- `INTEL_PMT_TELEMETRY` selecting `INTEL_PMT_DISCOVERY` means enabling telemetry implicitly pulls discovery infrastructure.

Study notes:
- For PMC SSRAM/PMT-backed platforms, `INTEL_PMT_TELEMETRY` is effectively part of the dependency chain even though that linkage is indirect in these files.
