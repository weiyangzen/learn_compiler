# Research: sources/bpf-next/drivers/platform/x86/amd/pmc/pmc.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmc/pmc.c`
- Purpose: main AMD PMC driver handling SMU messaging, S0i3/LPS0 callbacks, debugfs/sysfs diagnostics, and STB/MP2 extensions.
- Key symbols/config: global `struct amd_pmc_dev pmc`; `amd_pmc_send_cmd()` is the core mailbox helper with response-code decoding; `amd_pmc_s2idle_prepare/check/restore()` implement the ACPI LPS0 hooks; debugfs exposes `smu_fw_info`, `s0ix_stats`, and `amd_pmc_idlemask`.
- Dependencies/integration: probes from ACPI IDs, validates root PCI device IDs, reads SMU base address via SMN, registers `acpi_register_lps0_dev()`, uses RTC and serio for workarounds, and hands off STB support to `mp1_stb.c`/`mp2_stb.c`.
- Risks/study notes: many paths are CPU-ID specific; SMU logging and deepest-state validation are best-effort and often ignore intermediate command failures; suspend/resume behavior depends on firmware quirks and optional RTC adjustment for Cezanne.
