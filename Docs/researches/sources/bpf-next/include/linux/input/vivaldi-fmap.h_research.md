# Research: sources/bpf-next/include/linux/input/vivaldi-fmap.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/input/vivaldi-fmap.h`
Purpose: function-row physical mapping support for ChromeOS Vivaldi keyboards.  
Important symbols: `VIVALDI_MAX_FUNCTION_ROW_KEYS`, `struct vivaldi_data`, and `vivaldi_function_row_physmap_show()`.  
Dependencies/integration: used by keyboard drivers to expose top-row physical mapping consistently to userspace/firmware consumers.  
Risks/study notes: fixed maximum of 24 keys; mapping stores physical scan/usage identifiers, not Linux keycodes.
