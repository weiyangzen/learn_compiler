# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/input_switch_2400_defs.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_switch_2400_defs.h`
Compact helper macro/constants for ISP2400 input switching LUT encoding. `_HIVE_INPUT_SWITCH_GET_LUT_REG_ID` and `_GET_LUT_REG_LSB` map channel/format combinations into LUT register slots; select constants name routing targets like primary IF, secondary IF, or stream-to-memory. This is pure routing ABI. Risk is off-by-one in format bucket logic around `fmt_type >= 16`.
