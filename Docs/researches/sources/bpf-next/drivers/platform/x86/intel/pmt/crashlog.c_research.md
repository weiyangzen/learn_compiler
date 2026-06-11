# Research: sources/bpf-next/drivers/platform/x86/intel/pmt/crashlog.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmt/crashlog.c`
Purpose: PMT crashlog feature driver. It discovers crashlog-capable PMT entries, decodes supported crashlog versions, and exposes control/status sysfs knobs.

Important symbols/configuration:
- Header decode constants for crashlog type/version and register layout.
- `struct crashlog_info` describes per-version status/control bit assignments and sysfs group.
- Supported variants: type 1 version 0 and version 2 only.
- Sysfs attributes: `enable`, `trigger`; plus `clear`, `consumed`, `error`, `rearm` for version 2.
- Driver entry points: `pmt_crashlog_probe()` / `pmt_crashlog_remove()` on auxiliary device `intel_vsec.crashlog`.

Dependencies:
- Uses generic PMT class helpers from `class.c`.
- Depends on auxiliary bus instances created by Intel VSEC.

Integration role:
- One PMT feature consumer alongside telemetry/discovery.
- Demonstrates how PMT feature drivers layer custom control logic atop `intel_pmt_entry`.

Risks:
- Unsupported crashlog types/versions return `1` from header decode, which is treated by probe as “skip this resource”; behavior is intentional but easy to miss.
- Control paths rely on bit-level semantics from the discovery header version; a bad decode would expose wrong sysfs actions.

Study notes:
- Version 0 combines status/control in one register; version 2 splits them and adds richer state machine bits.
- Mutex coverage is focused on control register updates, not general reads.
