# Research: sources/bpf-next/drivers/input/mouse/vmmouse.c

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/mouse/vmmouse.c`
- Purpose: VMware/QEMU virtual PS/2 mouse driver that tunnels absolute and relative events through VMware hypercalls and exposes a second absolute input device.
- Important symbols/config: hypercall command constants, `vmmouse_enable()/disable()`, `vmmouse_report_events()`, `vmmouse_process_byte()`, `vmmouse_detect()`, and `vmmouse_init()`; supported hypervisors are explicitly limited to VMware and KVM.
- Dependencies/integration/risk: depends on `asm/vmware.h`, hypervisor detection, `psmouse`, and input core; integrates by hijacking the PS/2 channel, creating an extra absolute `input_dev`, and routing button events between relative and absolute devices; risk areas are hypercall protocol assumptions, queue-length validation, dual-device button-state coordination, and behavior when hypervisor support is partial or inconsistent.
