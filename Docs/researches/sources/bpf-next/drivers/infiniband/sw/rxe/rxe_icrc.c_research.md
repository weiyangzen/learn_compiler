# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_icrc.c

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_icrc.c`
- Purpose: RoCE ICRC generation and validation.
- Important symbols: `rxe_icrc_hdr()` normalizes IPv4/IPv6+UDP+BTH fields before CRC; `rxe_icrc_check()` validates the received CRC; `rxe_icrc_generate()` writes the outgoing CRC.
- Dependencies: `crc32_le`, packet/header accessors from `rxe_hdr.h`, skb IP header helpers, and opcode metadata for header lengths.
- Integration role: enforces wire-format integrity for RXE packets.
- Risks: correctness depends on masking the exact required fields (`ttl/hop_limit`, checksum, traffic class/flow label, BTH reserved bits). Small mistakes would break interoperability.
- Study notes: good file for protocol study because it shows precisely which fields are considered mutable versus protected by ICRC.
