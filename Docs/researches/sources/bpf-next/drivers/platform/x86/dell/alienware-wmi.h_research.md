# Research: sources/bpf-next/drivers/platform/x86/dell/alienware-wmi.h

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/alienware-wmi.h`
- Purpose: shared ABI/header for Alienware WMI drivers.
- Important symbols:
  - GUIDs: `LEGACY_CONTROL_GUID`, `LEGACY_POWER_CONTROL_GUID`, `WMAX_CONTROL_GUID`.
  - Interface/state enums: `LEGACY`, `WMAX`, plus control-state values for each.
  - Core structs: `alienfx_quirks`, packed `color_platform`, `alienfx_priv`, `alienfx_ops`, `alienfx_platdata`.
  - Conditional API exposure: legacy/WMAX init/exit helpers and `WMAX_DEV_GROUPS` macro.
- Dependencies/config: LED, platform device, WMI headers; behavior changes with `CONFIG_ALIENWARE_WMI_LEGACY` and `CONFIG_ALIENWARE_WMI_WMAX`.
- Integration role: central contract between the common platform driver and backend-specific WMI transport code.
- Risks:
  - `struct color_platform` field order is `blue, green, red`; code using RGB text input must repack carefully.
  - Header-level stubs mean call sites must tolerate `-ENODEV` when a backend is not compiled.
- Study notes: read this first when tracing symbol flow across the three Alienware source files.
