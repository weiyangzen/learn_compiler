# Research: sources/bpf-next/drivers/platform/x86/dell/dell-smbios-base.c

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dell-smbios-base.c`
- Purpose: common Dell SMBIOS abstraction layer, including token discovery, backend selection/registration, call filtering, and token sysfs export.
- Important symbols:
  - Backend registry: `struct smbios_device`, `dell_smbios_register_device()`, `dell_smbios_call()`.
  - Security/policy filters: `call_whitelist`, `call_blacklist`, `token_whitelist`, `token_blacklist`, enforced by `dell_smbios_call_filter()`.
  - DMI token parsing: `find_tokens()`, `parse_da_table()`, `da_supported_commands`, `da_tokens`.
  - Sysfs token export under `/sys/devices/platform/dell-smbios/tokens/`.
  - Dell laptop notifier chain for keyboard-backlight change events.
- Dependencies/config: DMI, platform device, capability checks, backend init helpers from WMI/SMM files.
- Integration role:
  - Initializes once on Dell/Alienware systems, discovers SMBIOS tokens from DMI type `0xda`, then registers available backends.
  - Front-end drivers like `dell-laptop` and `dell-pc` use `dell_send_request()` and token lookup APIs instead of talking to SMM/WMI directly.
- Risks:
  - Backend selection prefers highest `priority`; currently WMI backend wins over SMM when both are present.
  - Token duplicate handling zeroes later duplicates, which is pragmatic but lossy.
  - Filtering is critical security policy; mistakes expose raw firmware controls to userspace.
- Study notes: this is the central architectural piece of the Dell subtree.
