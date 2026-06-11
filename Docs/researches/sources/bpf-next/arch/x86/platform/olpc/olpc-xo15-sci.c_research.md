# Research: sources/bpf-next/arch/x86/platform/olpc/olpc-xo15-sci.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/olpc/olpc-xo15-sci.c`
XO-1.5 SCI path implemented as an ACPI driver: installs a GPE handler, drains the EC SCI queue in work context, updates power-supply state, and exposes a sysfs `lid_wake_on_close` control via a custom ACPI method. Dependencies are ACPI namespace/methods, OLPC EC, workqueues, and power-supply notifiers. Risk is firmware contract sensitivity: `_GPE` lookup and `\\_SB.PCI0.LID.LIDW` must exist and behave as expected.
