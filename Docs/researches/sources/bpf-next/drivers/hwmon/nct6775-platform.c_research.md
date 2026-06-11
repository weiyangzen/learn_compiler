# Research: sources/bpf-next/drivers/hwmon/nct6775-platform.c

Source group: `group-001891-f583dee579ff`
Grouped report: `Docs/researches/groups/group-001891-f583dee579ff_research.md`

## `sources/bpf-next/drivers/hwmon/nct6775-platform.c`
- Purpose: platform/Super-I/O transport for the NCT6775 core, including classic port-I/O access and ASUS WMI/ACPI-based access for boards that hide the hardware monitor behind firmware methods.
- Important symbols/config: `struct nct6775_sio_data` abstracts SIO access methods; `nct6775_find()` detects chips and base addresses; `nct6775_check_fan_inputs()` is the large pinmux/presence heuristic for fan/PWM channels; `nct6775_platform_probe_init()` adds VID, intrusion, and beep-related extras.
- Dependencies: direct I/O, ACPI, DMI, ASUS-specific WMI method IDs, regmap transport callbacks, and the shared core/header. PM suspend/resume stores and restores selected registers and SIO enable state.
- Integration role: module init registers the platform driver, scans `0x2e/0x4e`, optionally switches to WMI transport for whitelisted ASUS boards, allocates platform devices, and delegates sensor registration to `nct6775_probe()`.
- Risks: board support for WMI depends on exact DMI string matching; `force_id` can override hardware detection; the driver may forcibly enable the Super-I/O logical device or unlock NCT6791+ I/O mappings; fan/PWM presence detection is heavily chip- and board-specific and easy to regress.
- Study notes: the file contains two parallel regmap backends (`nct6775_reg_*` for direct I/O and `nct6775_wmi_reg_*` for firmware transport); the “other” attribute group is where `cpu0_vid`, `intrusion*_alarm`, `intrusion*_beep`, and `beep_enable` are attached.
