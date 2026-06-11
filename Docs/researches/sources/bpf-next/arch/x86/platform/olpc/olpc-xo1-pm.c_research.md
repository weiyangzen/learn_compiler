# Research: sources/bpf-next/arch/x86/platform/olpc/olpc-xo1-pm.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/olpc/olpc-xo1-pm.c`
XO-1 power-management layer binding CS5536 PM registers to suspend-to-RAM and power-off flows, including the low-level OFW sleep entry helper `xo1_do_sleep()`. Dependencies are CS5536 register definitions, OLPC EC/board detection, platform resources, and the assembly wakeup path in `xo1-wakeup.S`; integration occurs once both PMS and ACPI resource providers are present. Risk is very hardware-specific register programming and dependence on the firmware trampoline entry stored in `ofw_bios_entry`.
