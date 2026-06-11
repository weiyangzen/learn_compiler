# Research: sources/bpf-next/drivers/platform/x86/amd/x3d_vcache.c

Source group: `group-003080-01b4349b2339`
Grouped report: `Docs/researches/groups/group-003080-01b4349b2339_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/x3d_vcache.c`
- Purpose: simple ACPI platform driver for switching AMD 3D V-Cache systems between “frequency” and “cache” performance modes.
- Important symbols: module param `x3d_mode`; GUID `x3d_guid`; mode enum/string table; `amd_x3d_mode_switch()` for the `_DSM` call; sysfs attribute `amd_x3d_mode`; PM resume hook `amd_x3d_resume_handler()`.
- Dependencies: ACPI `_DSM`, platform driver binding on ACPI ID `AMDI0101`, sysfs attributes, device PM.
- Integration role: on probe it validates `_DSM` support, sets the initial mode from the module parameter, and then lets userspace view/change the mode through sysfs. Resume reapplies the cached mode.
- Risks: success is inferred from `_DSM` returning any object, with no parsing of returned status/value; mode state is cached in software and trusted on resume; only two modes are supported, so firmware extensions would need code changes.
- Study notes: the locking model is minimal but sufficient here: `curr_mode` is always read or changed under `data->lock`, and sysfs uses the same path as probe/resume.
