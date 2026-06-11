# Research: sources/bpf-next/drivers/platform/x86/intel/ishtp_eclite.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/ishtp_eclite.c`
- Purpose: ISHTP client/ACPI OpRegion bridge for ECLite firmware running on Intel ISH.
- Important symbols: command/data OpRegion handlers, message headers/protocol, async work for ACPI `_DSM` event invocation and reset recovery, `ecl_ishtp_cl_event_cb()`.
- Dependencies/integration: ISHTP client API, ACPI address space handlers for IDs `0x9E`/`0x9F`, ACPI device `INTC1035`, waitqueue-synchronized firmware reads/writes.
- Risks/study notes: protocol bounds are enforced against fixed 384-byte OpRegion buffer; suspend removes OpRegions except for S0 target; reset path fully tears down and re-establishes the client link.
