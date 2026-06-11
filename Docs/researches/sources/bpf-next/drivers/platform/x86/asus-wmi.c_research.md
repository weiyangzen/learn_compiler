# Research: sources/bpf-next/drivers/platform/x86/asus-wmi.c

Source group: `group-003081-1408909074bb`
Grouped report: `Docs/researches/groups/group-003081-1408909074bb_research.md`

## `sources/bpf-next/drivers/platform/x86/asus-wmi.c`
- Purpose: the main ASUS WMI platform driver, exposing hotkeys, LEDs, rfkill, backlight, hwmon/fans, platform profile, battery charge limit, GPU mux/eGPU/dGPU controls, screenpad, fn-lock, debugfs, and many legacy sysfs tunables.
- Important symbols/config:
  - Core WMI call helpers: `asus_wmi_evaluate_method3/5`, `asus_wmi_evaluate_method_buf`, `asus_wmi_evaluate_method_agfn`.
  - `struct asus_wmi` is the master per-device state object spanning input, LEDs, rfkill, fan modes/curves, platform profile, quirks, and exported coordination with `hid-asus`.
  - `fnlock_default` module param seeds `ASUS_WMI_DEVID_FNLOCK`.
  - Many features are compiled behind `CONFIG_ASUS_WMI_DEPRECATED_ATTRS`; visible sysfs ABI changes materially depend on that Kconfig.
  - `asus_ref` is a global synchronization bridge for keyboard backlight state sharing with `hid-asus`.
- Dependencies/integration:
  - Deeply tied to ACPI/WMI, backlight, sparse-keymap input, LED class, rfkill, hwmon, platform profile, PCI hotplug, battery hooks, i8042 filtering, and debugfs.
  - Exports symbols in namespace `ASUS_WMI` for sibling drivers/modules (`asus_wmi_evaluate_method`, `asus_wmi_get_devstate_dsts`, `asus_wmi_set_devstate`, MCU helpers, hid listener hooks).
  - Consumes declarations/macros from local header `asus-wmi.h`.
- Integration role:
  - Serves as ASUS’s central firmware abstraction layer: other ASUS drivers can register via `asus_wmi_register_driver()` and supply model-specific keymaps/quirks while reusing the common WMI feature plumbing.
  - Normalizes vendor-specific firmware controls into kernel-standard interfaces: `platform_profile`, `hwmon`, `backlight`, `rfkill`, `power_supply` battery hook, and LEDs.
- Risks:
  - Large feature surface with many firmware-specific assumptions and return-code conventions; unsupported-method detection varies by BIOS generation.
  - Considerable global/shared state (`asus_ref`, `used`, exported helpers) means ordering and teardown correctness matter.
  - Fan/custom-curve and GPU-mux/eGPU/dGPU logic encode platform policy constraints in software; mismatched firmware behavior could produce silent partial failures.
  - Several cleanup labels call unconditional exit helpers; correctness depends on those helpers tolerating partially initialized state.
- Study notes:
  - Best reading order: WMI method wrappers -> `struct asus_wmi` fields -> input/notify path -> LED/rfkill/backlight/platform-profile subsystems -> `asus_wmi_add/remove`.
  - The visible code shows two architectural layers: generic WMI transport helpers, then feature adapters that translate firmware bits into standard kernel ABIs.
