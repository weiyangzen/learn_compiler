# Research: sources/bpf-next/include/linux/pds/pds_adminq.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/pds/pds_adminq.h`
- Defines the PDS AdminQ/NotifyQ firmware ABI: command opcodes, event opcodes, command/completion structs, queue/LIF/client/vDPA/live-migration/fwctl payloads, and the top-level 64-byte command / 16-byte completion unions.
- Important symbols are `enum pds_core_adminq_opcode`, `enum pds_core_notifyq_opcode`, QCQ flag bits, `union pds_core_adminq_cmd`, `union pds_core_adminq_comp`, `union pds_core_notifyq_comp`, `pdsc_color_match()`, and `pdsc_adminq_post()`. The `static_assert`s make layout part of the ABI.
- Dependencies are mostly kernel endian/bitfield types/macros plus external enums/types referenced in comments or fields (`pds_core_status_code`, vif/hw-feature enums, `struct pdsc`). Several commands use DMA side buffers (`ident_pa`, `info_pa`, SGL addresses, query buffers) instead of inline payloads.
- Integration role: this is the transport contract between the PDS core driver, auxiliary clients, and device firmware. Client subdevices register via AdminQ, then proxy client-specific commands/events through wrapped payloads.
- Risks and study notes: layout is extremely fragile because many structs are `__packed` and overlaid in unions; little-endian conversion, version negotiation, color-bit handling, and SGL length/count validation are the main correctness hazards. The fwctl query/RPC area is a second protocol layered on top of AdminQ and is worth studying separately.
