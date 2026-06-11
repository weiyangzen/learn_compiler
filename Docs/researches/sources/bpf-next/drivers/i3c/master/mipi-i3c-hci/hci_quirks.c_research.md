# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/hci_quirks.c

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/hci_quirks.c`
- Purpose: AMD-specific register tuning helpers.
- Important symbols: timing register offsets and constants `AMD_SCL_I3C_OD_TIMING`, `AMD_SCL_I3C_PP_TIMING`; queue threshold register `QUEUE_THLD_CTRL`.
- Integration: `core.c` calls `amd_set_od_pp_timing()` and `amd_set_resp_buf_thld()` when quirk bits are present from ACPI match data.
- Behavior: one helper programs OD/PP timing and max TX hold time; the other forces response buffer threshold bits to zero.
- Risks/study notes: these write raw controller-specific offsets outside the generic HCI register block definitions, so portability depends entirely on quirk gating.
