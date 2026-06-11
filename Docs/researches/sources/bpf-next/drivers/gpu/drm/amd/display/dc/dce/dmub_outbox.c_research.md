# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_outbox.c

Source group: `group-001392-ec595458a84a`
Grouped report: `Docs/researches/groups/group-001392-ec595458a84a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_outbox.c`
Purpose: emits a single DMUB command to enable outbox1 notifications toward the host/x86 side. The only substantive symbol is `dmub_enable_outbox_notification`, which builds a `DMUB_CMD__OUTBOX1_ENABLE` command and sends it synchronously through `dc_wake_and_execute_dmub_cmd`. Dependencies are minimal: `dc_dmub_srv`, DMUB command definitions, and the generic DC context. Integration role: simple firmware-capability toggle, likely called during DMUB bring-up or event-path initialization. Risk/study note: there is no status verification or capability check here, so correctness depends on higher-level sequencing and DMUB firmware support.
