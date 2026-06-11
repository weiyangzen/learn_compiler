# Research: sources/bpf-next/drivers/ptp/ptp_chardev.c

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ptp/ptp_chardev.c`
Purpose: character-device / posix-clock user API implementation for PTP clocks, covering ioctls, event queues, poll/read semantics, and pin/event configuration mediation.

Important symbols/configuration: `ptp_open()` allocates a per-fd `timestamp_event_queue`; `ptp_ioctl()` dispatches all userspace commands; helpers validate/extinguish pin functions, EXTS/PerOut/PPS requests, and system-offset sampling APIs.

Dependencies: depends on `ptp_private.h` internal types, `struct ptp_clock_info` driver callbacks, posix clock infrastructure, debugfs, and capability checks.

Integration role: common front end shared by all PTP drivers registered through `ptp_clock_register()`. Driver-specific behavior comes through `info->enable`, `gettime/gettimex/getcrosststamp`, `verify`, and pin config arrays.

Risks: ioctl behavior is heavily capability/flag dependent, so driver `supported_*_flags` correctness matters; queue masking is per-open-file and easy to miss when debugging “missing” events; many paths rely on modern scoped guard helpers, so lock behavior is concise but easy to skim past.

Study notes: read `ptp_ioctl()` as the API map, then `ptp_open()/ptp_read()` for event delivery semantics. This file is where ABI validation lives.
