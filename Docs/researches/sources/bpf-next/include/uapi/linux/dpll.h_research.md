# Research: sources/bpf-next/include/uapi/linux/dpll.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/dpll.h`
- Auto-generated YNL/netlink UAPI for the `dpll` family (`DPLL_FAMILY_NAME`, version 1): it defines device/pin modes, lock states, quality levels, pin capabilities/types/directions/states, attribute enums (`dpll_a`, `dpll_a_pin`), commands (`dpll_cmd`), and multicast group name.
- There are no structs here, so consumers build netlink messages from these enums and scaling constants like `DPLL_TEMP_DIVIDER`, `DPLL_PHASE_OFFSET_DIVIDER`, and `DPLL_PIN_MEASURED_FREQUENCY_DIVIDER`; study it as a generated attribute vocabulary whose ABI is tied to the YAML spec named in the header.
