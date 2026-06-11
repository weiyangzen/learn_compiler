# Research: sources/bpf-next/drivers/platform/x86/asus-wmi.h

Source group: `group-003081-1408909074bb`
Grouped report: `Docs/researches/groups/group-003081-1408909074bb_research.md`

## `sources/bpf-next/drivers/platform/x86/asus-wmi.h`
- Purpose: public interface for ASUS model-specific drivers that reuse the common `asus-wmi.c` core.
- Important symbols/config:
  - Event/key constants such as `ASUS_WMI_KEY_IGNORE`, `ASUS_WMI_KEY_ARMOURY`, `ASUS_WMI_BRN_DOWN/UP`.
  - `enum asus_wmi_tablet_switch_mode` selects which firmware signal maps to tablet-mode reporting.
  - `struct quirk_entry` carries per-model behavior switches: wireless hotplug, backlight semantics, ALS forcing, fan suppression, i8042 filtering, display-toggle handling, `wapf`, and `xusb2pr`.
  - `struct asus_wmi_driver` defines the callback and metadata contract for registering a consumer driver with the core.
- Dependencies/integration:
  - Depends on `platform_device.h` and `i8042.h`.
  - Declares `asus_wmi_register_driver()` / `asus_wmi_unregister_driver()` implemented in `asus-wmi.c`.
- Integration role:
  - This header is the ABI boundary between the generic ASUS WMI engine and board/family-specific frontends.
- Risks:
  - `quirk_entry`/callback surface is broad and loosely typed; incorrect combinations can alter major runtime behavior without compile-time protection.
- Study notes:
  - Read this before `asus-wmi.c`; it explains why the C file mixes generic machinery with driver-supplied keymaps, event GUIDs, and filters.
