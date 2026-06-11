# Research: sources/bpf-next/drivers/platform/x86/tuxedo/nb04/wmi_util.h

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/tuxedo/nb04/wmi_util.h`
- Purpose/integration: protocol header for the NB04 WMI interface, defining method IDs, enums, packed unions, and helper prototypes shared by `wmi_ab.c` and `wmi_util.c`.
- Key symbols/deps/risks: `union tux_wmi_xx_8in_80out_*` models `TUX_GET_DEVICE_STATUS`; `union tux_wmi_xx_496in_80out_*` models `TUX_KBL_SET_MULTIPLE_KEYS`; constants describe keyboard layouts, keyboard lighting types, default colors, and app pages. Study note: these packed layouts are the firmware ABI, so field order/size changes are dangerous.
