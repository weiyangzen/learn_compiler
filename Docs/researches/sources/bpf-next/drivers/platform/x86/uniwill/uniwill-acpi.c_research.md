# Research: sources/bpf-next/drivers/platform/x86/uniwill/uniwill-acpi.c

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/uniwill/uniwill-acpi.c`
- Purpose/integration: core Uniwill platform driver. It exposes EC-backed features via sysfs, hwmon, LED multicolor, battery extensions, input hotkeys, suspend/resume state restore, and DMI-scoped feature descriptors; it binds to ACPI device `INOU0000` but only registers after a DMI allowlist match unless `force=1`.
- Key symbols/deps: large sets of `EC_ADDR_*` register constants encode the EC ABI; `struct uniwill_data` holds regmap, feature bitmap, locks, notifier/input state, battery hook, and LED state; `uniwill_ec_bus` wraps ACPI `ECRR`/`ECRW` into regmap; `uniwill_attrs` exposes toggles like `fn_lock`, `super_key_enable`, `rainbow_animation`, `ctgp_offset`, `usb_c_power_priority`; `uniwill_ops`/`uniwill_chip_info` export temperature/fan/PWM hwmon; `uniwill_extension` extends batteries with health and charge threshold; `uniwill_dmi_table[]` maps many boards to feature-set descriptors.
- Risks/study notes: this file is heavily table- and firmware-dependent. The hardcoded EC register map and per-model feature descriptors are the critical integration contract, and `force` mode sets `device_descriptor.features = UINT_MAX`, which can expose unsupported register writes. Suspend/resume correctness depends on explicitly restoring volatile EC state outside regcache. Device-specific probe callbacks (`phxtxx1_probe`, `phxarx1_phxaqf1_probe`) are where hidden feature branching happens, so they are worth reviewing before modifying feature flags.
