# Research: sources/bpf-next/drivers/platform/x86/intel/Kconfig

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/Kconfig`
- Purpose: top-level Kconfig menu for Intel x86 platform drivers plus direct config entries for individual drivers.
- Important configuration: sources subdirectories (`atomisp2`, `ifs`, `int1092`, `int3472`, `pmc`, `pmt`, `wmi`, etc.); selects and depends-on chains define which buses/subsystems are mandatory.
- Integration role: controls which objects in `drivers/platform/x86/intel/Makefile` build, and encodes module names in help text.
- Risks/study notes: some options hard-depend on exact built/module states of other drivers (`CHARGER_BQ24190`, `USB_ROLES_INTEL_XHCI`, `TYPEC_MUX_PI3USB30532`), so config mismatches can silently suppress feature availability.
