# Research: sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/biosattr-interface.c

Source group: `group-003084-d40ce43392f5`
Grouped report: `Docs/researches/groups/group-003084-d40ce43392f5_research.md`

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/biosattr-interface.c`
- Purpose: low-level WMI transport and BIOS-setting write path for `hp-bioscfg`.
- Important symbols/config: `struct bios_args` flex buffer; `hp_set_attribute()` builds UTF-16 name/value/auth payloads; `hp_wmi_perform_query()` wraps `wmi_evaluate_method()` with dynamic input sizing and `mid` selection; `hp_wmi_set_bios_setting()` targets `HP_WMI_SET_BIOS_SETTING_GUID`.
- Dependencies/integration: depends on shared driver state `bioscfg_drv`, password/SPM helpers from other `hp-bioscfg` files, ACPI/WMI buffer conventions, and UTF conversion helpers from `bioscfg.c`.
- Risks/study notes: write path serializes on `bioscfg_drv.mutex`; positive BIOS return codes are normalized by `hp_wmi_error_and_message()`; output copies use `memcpy_and_pad()`, so callers must pass correct `outsize`; probe/remove for the WMI driver are effectively no-ops beyond mutex touch.
