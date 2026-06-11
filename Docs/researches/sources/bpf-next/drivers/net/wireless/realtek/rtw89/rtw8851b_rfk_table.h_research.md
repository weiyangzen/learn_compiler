# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_rfk_table.h

Source group: `group-002900-2249e8cca1b6`
Grouped report: `Docs/researches/groups/group-002900-2249e8cca1b6_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_rfk_table.h`
Purpose: this header is the public declaration surface for the RFK tables defined in the companion `.c` file.

Important symbols/configuration:
- It includes `phy.h` to obtain `struct rtw89_rfk_tbl`.
- It declares one `extern const struct rtw89_rfk_tbl ..._tbl;` per calibration table, matching the `.c` file’s `RTW89_DECLARE_RFK_TBL(...)` outputs.
- Naming is systematic and mirrors calibration roles: `rtw8851b_dadck_*`, `dack_*`, `iqk_*`, `tssi_*`, `nctl_post_*`.

Dependencies:
- The header depends on `phy.h` for the table type and likely related RFK infrastructure.
- Consumers depend on this header instead of the raw arrays, which keeps the array internals private to the `.c` file.

Integration role:
- It is the linkage contract between the data-definition file and the rest of the RTW8851B RF-calibration implementation.
- By exporting only `rtw89_rfk_tbl` objects, it hides the `struct rtw89_reg5_def[]` storage details and encourages access through the common RFK table abstraction.

Risks:
- Header/source drift is the main maintenance risk: missing declarations, stale names, or mismatched symbol suffixes would fail integration.
- There is no grouping or comments beyond naming, so consumers must already know which table fits which calibration step.

Study notes:
- Use this file as the index for the available RFK sequences.
- The `_tbl` suffix is the key distinction: the header exports table objects, not the backing `*_defs[]` arrays.
