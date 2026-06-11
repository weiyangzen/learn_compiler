# Research: sources/bpf-next/drivers/platform/chrome/wilco_ec/telemetry.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/telemetry.c`
- Purpose: exposes an allowlisted Wilco EC telemetry command channel through `/dev/wilco_telemN`.
- Important symbols: `check_telem_request()` validates command code, reserved byte, exact/maximum argument size, and special `always1` requirement for battery PPID; session model stores one request/response pair per open fd; single-opener enforced by `atomic_t available`.
- Dependencies/config: cdev/class/IDA, Wilco mailbox API, platform data passed from core child registration.
- Integration role: userspace binary ABI for enterprise/diagnostic telemetry while constraining arbitrary EC access.
- Risks: `read()` returns whatever count userspace requests up to 32 bytes rather than a fixed response length; only one outstanding response per open file; wrong-sized writes return `-EMSGSIZE`/`-EINVAL`.
- Study notes: unlike debugfs raw access, this path always sends a fully zeroed fixed-size request struct after validating that the meaningful prefix is allowlisted.
