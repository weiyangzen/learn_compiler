# Research: sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x01_uclass.h

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x01_uclass.h`
Defines older host1x uclass register offsets and field encoders for syncpoint increment/wait, wait-base operations, indirect register access, and load-syncpt-base. Integration role: opcode construction support used via `opcodes.h`. Risk/study note: there is a duplicate `#define HOST1X_UCLASS_INDOFF_INDROFFSET_F(v)` near the end; harmless if identical, but it is a maintenance smell.
