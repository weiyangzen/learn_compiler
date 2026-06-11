# Research: sources/bpf-next/arch/x86/platform/olpc/olpc-xo1-sci.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/olpc/olpc-xo1-sci.c`
Large XO-1 SCI handler combining ACPI/CS5536 SCI interrupt setup, EC SCI queue draining, lid/ebook/power-button input devices, wakeup policy, and a sysfs `lid_wake_mode` knob. Key dependencies are CS5535 GPIO/PME routing, OLPC EC commands, input/power-supply subsystems, and suspend/resume callbacks. Risks are complex event ordering around lid inversion quirks, workqueue-vs-interrupt interactions, and manual GPIO/SCI routing state that is easy to desynchronize.
