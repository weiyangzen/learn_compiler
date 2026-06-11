# Research: sources/bpf-next/drivers/message/fusion/lsi/mpi_log_fc.h

Source group: `group-002280-82b6118864cc`
Grouped report: `Docs/researches/groups/group-002280-82b6118864cc_research.md`

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_log_fc.h`
- Purpose: enumerates Fibre Channel-specific `IOCLogInfo` values returned in generic MPI replies.
- Important symbols: `MpiIocLogInfoFc_t` enum, grouped by subclass prefixes such as initiator (`0x20000000`), target (`0x21000000`), LAN (`0x22000000`), link (`0x24000000`), invalid-field (`0x26000000`), and state-change (`0x27000000`).
- Dependencies: no structs here; it plugs into reply fields like `IOCLogInfo` declared in other headers.
- Integration role: decoder table for firmware-originated failure/status reporting on FC controllers. Consumers can classify failures by the encoded subclass nibble and low 24-bit detail.
- Risks: values are wire/API constants, so order and numeric stability matter. Comments say new codes should be appended to preserve firmware compatibility.
- Study notes: the header documents the 32-bit encoding scheme clearly; use it as the reference when interpreting FC `IOCLogInfo` instead of inferring from raw hex.
