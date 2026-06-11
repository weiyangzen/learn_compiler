# Research: sources/bpf-next/drivers/ptp/ptp_vmclock.c

Source group: `group-003114-781d9e508c8a`
Grouped report: `Docs/researches/groups/group-003114-781d9e508c8a_research.md`

## `sources/bpf-next/drivers/ptp/ptp_vmclock.c`
- Purpose: PTP and miscdevice frontend for Amazon/LM-safe VMCLOCK shared-memory devices, usable through ACPI or DT and optionally capable of crosstimestamping against the guest system clock.
- Important symbols/config: `struct vmclock_state`, ABI validation macros (`VMCLOCK_MIN_SIZE`, `VMCLOCK_FIELD_PRESENT`), `vmclock_get_crosststamp()` shared-memory sequence protocol, optional x86/KVM-clock conversion path, and a miscdevice that exposes the ABI page via `read`/`mmap`/`poll`.
- Dependencies: platform/ACPI resource discovery, shared-memory mapping, waitqueues/notifications, `uapi/linux/vmclock-abi.h`, PTP core, and on x86 optional pvclock/KVM clock helpers.
- Integration role: probe maps the shared ABI page, validates it, allocates an instance ID/name, optionally installs ACPI or IRQ-based notifications, optionally registers a miscdevice if the page is large enough, and registers a PHC only if timing fields are present and the counter/time type can be translated.
- Risks: end-of-probe availability check uses `if (!st->miscdev.minor && !st->ptp_clock)`, but `miscdev.minor` is initialized to `MISC_DYNAMIC_MINOR`, so this does not reliably mean “miscdevice absent”; ACPI resource screening compares region size against `sizeof(st->clk)` in one path, which is only pointer-sized; shared-memory reads rely on hypervisor write barriers and bounded retry timing.
- Study notes: the core algorithm computes current time as `reference_time + (cycle_delta * period)` in fixed-point seconds, then converts UTC to TAI when an offset is present; the miscdevice exists for raw ABI access, while the PTP registration is conditional on enough semantic information being available.
