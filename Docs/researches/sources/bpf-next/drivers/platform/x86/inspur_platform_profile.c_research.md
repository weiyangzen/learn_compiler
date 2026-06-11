# Research: sources/bpf-next/drivers/platform/x86/inspur_platform_profile.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/inspur_platform_profile.c`
- Purpose: WMI-backed platform profile driver for Inspur systems, exposing Linux `platform_profile` modes through BIOS GUID `596C31E3-332D-43C9-AEE9-585493284F5D`.
- Key symbols: `inspur_wmi_perform_query()` wraps `wmidev_evaluate_method()` and enforces buffer type/size; method IDs `INSPUR_WMI_GET_POWERMODE`/`SET_POWERMODE`; profile translation between Inspur EC values and `PLATFORM_PROFILE_*`.
- Dependencies/integration: ACPI/WMI, `platform_profile` core, registered from `inspur_wmi_probe()` via `devm_platform_profile_register()`.
- Risks/study notes: protocol is rigidly 4-byte buffers; unexpected ACPI object type/length or unknown mode values become `-EINVAL`; EC return code in `ret_code[0]` maps failures to `-EBADRQC`.
