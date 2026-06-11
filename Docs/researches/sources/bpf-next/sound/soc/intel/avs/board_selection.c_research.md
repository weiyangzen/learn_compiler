# Research: sources/bpf-next/sound/soc/intel/avs/board_selection.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/board_selection.c`
Purpose: central AVS board enumerator that maps PCI platform IDs and ACPI codec IDs to ASoC machine drivers, then spawns per-board `platform_device`s and companion AVS components. Key symbols are the per-platform `snd_soc_acpi_mach` tables, `i2s_boards[]`, `obsolete_card_names`/`i2s_test` module params, and the registration helpers `avs_register_board*_pdata()`, `avs_register_*_board[s]()`. Dependencies are ACPI/NHLT presence checks, DMI quirks, `avs_mach_pdata`, and external component registration helpers such as `avs_register_i2s_component()`. Integration role: it is the bridge from detected endpoints/codecs to concrete machine-driver modules and topology filenames. Risks/study notes: several tables use compound-literal `pdata`/`tdms` storage and rely on safe lifetime after static initialization; `avs_register_i2s_boards()` logs and continues on partial failures, so missing audio paths can be non-fatal and easy to miss.
