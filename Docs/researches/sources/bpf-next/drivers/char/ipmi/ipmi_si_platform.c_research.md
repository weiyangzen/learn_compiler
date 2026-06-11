# Research: sources/bpf-next/drivers/char/ipmi/ipmi_si_platform.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_platform.c`
- Purpose: platform-bus discovery path for SI IPMI devices across generic platform resources, Device Tree, ACPI, and DMI-backed platform devices.
- Important configuration: module params `tryplatform`, `tryacpi`, `tryopenfirmware`, `trydmi` gate individual discovery sources.
- Important symbols: `platform_ipmi_probe()` reads firmware/device properties (`addr-source`, `ipmi-type`, `reg-size`, `reg-shift`, `slave-addr`), extracts resources via `ipmi_get_info_from_resources()`, sets IRQ, then calls `ipmi_si_add_smi()`; `of_ipmi_probe()` and `acpi_ipmi_probe()` implement source-specific parsing.
- ACPI specifics: `_IFT` selects KCS/SMIC/BT, `_GPE` can install an ACPI GPE handler via `acpi_gpe_irq_setup()`, and `request_module_nowait("acpi_ipmi")` is triggered after successful probing.
- Integration role: `ipmi_probe()` tries OF first, then ACPI, then generic platform properties; `ipmi_platform_driver` binds named pseudo-devices like `dmi-ipmi-si`, `hardcode-ipmi-si`, `hotmod-ipmi-si`.
- Risks/study notes: `platform_ipmi_probe()` ignores the return value of `ipmi_si_add_smi()` and always returns `0`, which can hide registration failures. Resource spacing inference only looks at the first two same-type resources.
