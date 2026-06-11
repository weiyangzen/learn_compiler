# Research: sources/bpf-next/drivers/gpu/drm/i915/vlv_iosf_sb.c

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/vlv_iosf_sb.c`
Implements Valleyview/Cherryview IOSF sideband access. `vlv_iosf_sb_get()/put()` serialize access and add special PUNIT acquisition/release plus Valleyview CPU-latency/QoS handling; `vlv_sideband_rw()` does the actual MMIO mailbox transaction with doorbell busy waits and preemption disabled; `vlv_iosf_sb_read()/write()` map logical units to devfn/port/opcode and enforce the lock/locked-unit contract. Dependencies include uncore MMIO, `iosf_mbi` PUNIT arbitration, platform checks, QoS, and sideband register definitions; integration role is a low-level transport for power/display-related sideband registers. Risks: timing-sensitive hardware protocol, explicit sleep-prevention workaround for Bay Trail, and lock ordering correctness are all central here.
