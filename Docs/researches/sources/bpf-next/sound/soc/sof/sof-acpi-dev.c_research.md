# Research: sources/bpf-next/sound/soc/sof/sof-acpi-dev.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/sof-acpi-dev.c`
- Purpose: ACPI-facing SOF probe/remove and PM bootstrap.
- Important symbols/configuration: deprecated module params `fw_path` and `tplg_path` still populate `ipc_file_profile_base`; `sof_acpi_debug` bit `SOF_ACPI_DISABLE_PM_RUNTIME` suppresses runtime PM enablement; `sof_acpi_probe()` builds `snd_sof_pdata` and calls `snd_sof_device_probe()`.
- Dependencies/integration: uses exported PM ops `sof_acpi_pm` and generic SOF device probe/remove helpers; includes Intel ACPI-related headers but the visible logic is generic.
- Risks: runtime PM policy can be globally disabled by module param; descriptor must provide valid ops or probe fails immediately.
- Study notes: thin wrapper, but it shows how transport-neutral SOF core gets instantiated on ACPI platforms.
