# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/pltdrv.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/pltdrv.c`
Purpose: Fallback platform-device instantiator for older systems lacking ACPI enumeration of `intel_pmc_core`.

Important symbols/configuration:
- `intel_pmc_core_platform_ids[]`: restricted CPU list for forced instantiation; intentionally does not grow for new platforms.
- `pmc_core_platform_init()`: skips if ACPI already exposes `INT33A1`, skips most VMs except Xen dom0, and registers a synthetic `platform_device`.

Dependencies:
- Uses ACPI presence checks, x86 CPU matching, Xen hypervisor helpers, and generic platform-device APIs.

Integration role:
- Provides the `intel_pmc_core` device node required for `core.c` on legacy firmware that omitted the ACPI device.
- Separate from the actual feature support matrix in `core.c`.

Risks:
- Deliberately frozen CPU list means newer platforms must rely on ACPI and will not be force-probed here.
- Manual device creation is global/static and assumes exactly one platform device.

Study notes:
- This is enumeration glue, not PMC logic.
- The comment explicitly documents why no new platforms should be added.
