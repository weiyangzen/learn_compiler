# Research: sources/bpf-next/arch/parisc/kernel/pdc_chassis.c

Source group: `group-000804-404d12144bf7`
Grouped report: `Docs/researches/groups/group-000804-404d12144bf7_research.md`

## `sources/bpf-next/arch/parisc/kernel/pdc_chassis.c`
- Purpose: sends chassis status codes to firmware and optionally exposes chassis warning state via procfs.
- Important symbols/configuration: boot parameter parser `pdc_chassis_setup` (`pdcchassis=`), notifier callbacks `pdc_chassis_panic_event` and `pdc_chassis_reboot_event`, init entry `parisc_pdc_chassis_init`, public status sender `pdc_chassis_send_status`, optional proc reader `pdc_chassis_warn_show`. Behavior is gated by `CONFIG_PDC_CHASSIS`, `CONFIG_PDC_CHASSIS_WARN`, `CONFIG_PROC_FS`, `CONFIG_64BIT`, and `CONFIG_CHASSIS_LCD_LED`.
- Dependencies: PDC/PAT firmware interfaces, panic/reboot notifier chains, LED/LCD support, and procfs.
- Integration role: ties kernel lifecycle events to firmware-visible chassis state, so panic/reboot/shutdown state can surface on management hardware or front-panel displays.
- Risks: support matrix is narrow and split between PAT 64-bit machines and older non-PAT chassis-display calls; unsupported message types return `-1`; proc warning support may be absent on some systems and is discovered at runtime.
- Study notes: the file is mostly policy around firmware hooks. The mapping from `PDC_CHASSIS_DIRECT_*` to PAT log messages or legacy display codes is the key reference.
