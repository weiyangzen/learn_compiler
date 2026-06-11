# Research: sources/bpf-next/drivers/platform/x86/amd/pmc/pmc-quirks.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmc/pmc-quirks.c`
- Purpose: DMI-driven PMC platform workarounds for suspend/resume firmware bugs.
- Key symbols/config: `struct quirk_entry` currently carries `s2idle_bug_mmio` and `spurious_8042`; `fwbug_list[]` maps many Lenovo/ASUS/Framework/etc. systems to one of three quirk presets.
- Dependencies/integration: PMC core calls `amd_pmc_quirks_init()` during probe and `amd_pmc_process_restore_quirks()` after resume; NVMe-related workaround clears a bit in FCH scratch MMIO.
- Risks/study notes: quirk matching is entirely DMI-string based; `disable_8042_wakeup` defaults on Cezanne and may be overridden by quirks; this file is policy-heavy and likely to grow with platform reports.
