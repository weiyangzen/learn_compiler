# Research: sources/bpf-next/arch/x86/platform/olpc/olpc-xo1-rtc.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/olpc/olpc-xo1-rtc.c`
Registers a custom `rtc_cmos` platform device for XO-1, fills CMOS layout from MSRs, disables the legacy RTC path, and wires RTC wake to the XO-1 PM wake-mask helpers. Dependencies are OF device-tree presence (`olpc,xo1-rtc`), `olpc_xo1_pm_wakeup_*()`, RTC resources, and x86 platform legacy hooks. Study note: this is a glue layer, not an RTC implementation.
