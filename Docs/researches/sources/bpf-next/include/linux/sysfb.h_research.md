# Research: sources/bpf-next/include/linux/sysfb.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/sysfb.h`
- Purpose: generic system-framebuffer interface for firmware-provided displays, especially on x86/EFI, with helpers for mode parsing, quirks, and simplefb handoff.
- Important symbols/config: DMI machine enum, `efifb_dmi_info`, `sysfb_display_info`, global `sysfb_primary_display`, and helpers like `sysfb_disable()`, `sysfb_handles_screen_info()`, `sysfb_apply_efi_quirks()`, `sysfb_parse_mode()`, and `sysfb_create_simplefb()`. Feature surface depends on `CONFIG_SYSFB`, `CONFIG_EFI`, and `CONFIG_SYSFB_SIMPLEFB`.
- Dependencies/integration: includes screen info, simplefb platform data, EDID, and platform device types. It bridges firmware screen descriptors to Linux framebuffer/platform-device creation.
- Risks/study notes: many helpers compile to no-ops or error pointers when configs are absent, so callers must branch on feature support. The DMI/model enum and EFI quirk tables are platform-ABI sensitive because they encode machine-specific framebuffer overrides.
