# Research: sources/bpf-next/arch/arm64/kernel/armv8_deprecated.c

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/kernel/armv8_deprecated.c`
Purpose: runtime handling for deprecated/obsolete AArch32 instructions on arm64, with emulation, optional hardware enablement, and sysctl control.

Important symbols/configuration: `insn_emulation_mode`, `legacy_insn_status`, per-instruction descriptors, SWP/SWPB emulation with LL/SC loops, CP15 barrier emulation, `setend` emulation, sysctl handler `emulation_proc_handler()`, CPU-wide hardware toggling, `try_emulate_armv8_deprecated()`, and `armv8_deprecated_init()`.

Dependencies/integration: relies on compat mode detection, instruction decode helpers, uaccess windows, perf software events, tracepoints from `trace-events-emulation.h`, CPU hotplug, and sysctl registration.

Risks/study notes: SWP emulation deliberately retries only a bounded number of LL/SC loops before returning `-EAGAIN` and rescheduling, which avoids livelock. Mode changes race with traps, so trap handling treats `INSN_HW`/`INSN_EMULATE` conservatively to avoid spurious undef exceptions.
