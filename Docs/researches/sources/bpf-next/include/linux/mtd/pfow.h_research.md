# Research: sources/bpf-next/include/linux/mtd/pfow.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/pfow.h`
- Purpose: PFOW (Primary Function Overlay Window) register definitions and helper for LPDDR flash command submission.
- Key symbols: PFOW register offsets, LPDDR command codes/status bits, `send_pfow_command()` helper that writes command/address/count/data then triggers execution.
- Dependencies/integration: relies on `map_info`, `map_write()`, and `CMD()` from `qinfo.h`/map abstractions. Risk/study notes: command helper splits address/length across lower/upper words based on `map_bankwidth(map)`, so bus width directly affects register programming.
