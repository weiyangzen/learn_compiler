# Research: sources/bpf-next/drivers/platform/x86/intel/pmt/Makefile

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmt/Makefile`
Purpose: Object build wiring for PMT subdrivers.

Important symbols/configuration:
- `obj-$(CONFIG_INTEL_PMT_CLASS) += pmt_class.o`
- `obj-$(CONFIG_INTEL_PMT_TELEMETRY) += pmt_telemetry.o`
- `obj-$(CONFIG_INTEL_PMT_CRASHLOG) += pmt_crashlog.o`
- `obj-$(CONFIG_INTEL_PMT_DISCOVERY) += pmt_discovery.o`
- `obj-$(CONFIG_INTEL_PMT_KUNIT_TEST) += pmt-discovery-kunit.o`

Dependencies:
- Mirrors the Kconfig symbols one-to-one.

Integration role:
- Encodes the actual binary/module names referenced in Kconfig help and imported namespaces.

Risks:
- None visible; standard Linux `obj-*` composition.

Study notes:
- `pmt_discovery.o` is built from `discovery.o features.o`, so discovery functionality is split even though those source files are not in this subset.
