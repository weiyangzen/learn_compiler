# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/input_formatter_global.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/input_formatter_global.h`
Shared IF/global hardware definition file: switch LUT encoding helpers, IF register offsets, STR2MEM register-address translations, shared `input_formatter_cfg_s`, and reset/switch metadata externs. It is the ABI contract for both regular IF and stream-to-memory paths; study it carefully because the LUT/FSYNC encoding scheme is compact, redundant, and easy to misroute.
