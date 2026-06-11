# Research: sources/bpf-next/arch/x86/kernel/cpu/mce/amd.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mce/amd.c`
- Purpose: AMD/Hygon MCE backend for SMCA/legacy bank setup, threshold interrupt infrastructure, deferred-error handling, sysfs threshold devices, bank typing, filtering, and address usability logic.
- Important symbols: `mce_amd_feature_init()`, `smca_configure()`, `smca_bsp_init()`, `amd_filter_mce()`, `amd_clear_bank()`, `amd_mce_usable_address()`, `mce_threshold_create_device()` / `remove_device()`, and the SMCA metadata tables `smca_hwid_mcatypes[]`, `smca_names[]`.
- Dependencies/config: relies on `mce_flags.smca/succor/amd_threshold`, per-CPU `mce_banks_array`, APEI threshold limit via `mce_get_apei_thr_limit()`, APIC EILVT setup, SMCA MSR ranges, CPU hotplug-created `mce_device`, and sysfs/kobject APIs.
- Integration role: called from generic MCE core for vendor init, bank clearing, filter decisions, storm handling, and memory-error classification. It also populates per-CPU threshold sysfs trees under MCE devices.
- Risks/study notes: threshold sysfs uses dynamic kobjects per CPU/bank/block and can race with CPU offline; several quirks disable thresholding or filter bogus reports on specific families/models; SMCA bank naming and typing are derived from `MCA_IPID`, so unknown tuples degrade to generic names.
