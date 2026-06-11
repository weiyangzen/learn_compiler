# Research: sources/bpf-next/drivers/gpu/host1x/hw/opcodes.h

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/opcodes.h`
Defines helpers to build host1x command words and host-class payloads: waits, base loads, indirect register access, gathers, stream IDs, payloads, and MLOCK acquire/release. It depends on the active generation’s uclass macros. Integration role: canonical opcode construction layer used by channel and CDMA code. Study note: this file is the best compact map from high-level submission concepts to raw push-buffer words.
