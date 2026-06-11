# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-bxt-match.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-bxt-match.c`
Broxton/Apollolake I2S machine tables plus a DMI-based `apl_quirk()` that can suppress one match on specific RVP boards. Important symbols are `apl_table`, `apl_quirk()`, and `snd_soc_acpi_intel_bxt_machines[]`; study the quirk path because it alters otherwise static ACPI matching through board identity.
