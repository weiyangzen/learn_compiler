# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/table.h

Source group: `group-002871-330fefea2817`
Grouped report: `Docs/researches/groups/group-002871-330fefea2817_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/table.h`
- Purpose: exports the RTL8192EE table symbols and their expected element counts.
- Important symbols/configuration: `*_LEN` macros for each array and `extern u32 ...[]` declarations.
- Dependencies: `linux/types.h` only; consumers in PHY/RF init code depend on these lengths matching the compiled arrays.
- Integration role: ABI boundary between generated/static table data and the code that iterates it.
- Risks: the lengths are manual constants, so array edits in `table.c` can silently desynchronize from header metadata.
- Study notes: counts are element counts, not byte sizes; callers need to iterate in the proper stride for each table format.
