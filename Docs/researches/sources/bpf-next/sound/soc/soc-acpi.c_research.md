# Research: sources/bpf-next/sound/soc/soc-acpi.c

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/soc-acpi.c`
This file provides ACPI-based machine matching and SoundWire slave-discovery helpers. `snd_soc_acpi_find_machine()` iterates machine tables using `snd_soc_acpi_id_present()`, which can match either `machine->id` or `comp_ids` and may overwrite `machine->id`; other exports are package extraction by HID (`snd_soc_acpi_find_package_from_hid()`), codec-list presence quirking (`snd_soc_acpi_codec_list()`), and `snd_soc_acpi_sdw_link_slaves_found()` which validates that all ACPI-described SDW slaves are present, including `unique_id` handling for identical devices. Dependencies are ACPI object evaluation and SoundWire peripheral arrays; risk is that machine descriptors are treated as mutable configuration, not immutable tables.
