# Research: sources/bpf-next/drivers/platform/x86/dell/dell-pc.c

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dell-pc.c`
- Purpose: Dell thermal/platform-profile driver for supported Dell systems regardless of form factor.
- Important symbols:
  - Thermal mode bit definitions `DELL_BALANCED`, `DELL_COOL_BOTTOM`, `DELL_QUIET`, `DELL_PERFORMANCE`.
  - SMBIOS thermal helpers `thermal_get_mode()`, `thermal_get_supported_modes()`, `thermal_set_mode()`.
  - `platform_profile_ops` implementation maps SMBIOS thermal modes onto Linux `platform_profile` options.
- Dependencies/config: DMI, Dell SMBIOS core, faux device framework, platform_profile subsystem.
- Integration role:
  - Creates a faux device on Dell systems; faux probe checks `CLASS_INFO` support, discovers thermal modes, and registers a platform-profile provider.
  - Reuses the same SMBIOS class/select (`SELECT_THERMAL_MANAGEMENT`) that `dell-laptop` blocks from userspace.
- Risks:
  - Only one current mode bit is expected; unexpected firmware combinations return `-ENXIO`.
  - `thermal_platform_profile_probe()` re-applies the current mode to “sync ACPI”, so probe has a side effect.
- Study notes: this is a focused alternative to `dell-laptop` for generic Dell thermal profile control.
