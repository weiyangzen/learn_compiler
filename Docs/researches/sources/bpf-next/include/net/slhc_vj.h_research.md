# Research: sources/bpf-next/include/net/slhc_vj.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/slhc_vj.h`
- Purpose: Van Jacobson TCP/IP header compression definitions for SLIP/serial links.
- Important symbols: packet type and change-bit macros (`SL_TYPE_*`, `NEW_*`, `SPECIAL_*`), `struct cstate`, `struct slcompress`, and APIs `slhc_init()`, `slhc_compress()`, `slhc_uncompress()`, `slhc_remember()`, `slhc_toss()`.
- Dependencies/integration: depends on IPv4/TCP header layouts and serial-line framing code elsewhere; keeps per-conversation saved header state.
- Risks: ancient, stateful compression protocol with array/ring-managed connection slots; decompressor state loss requires toss/resync behavior. Option buffers are fixed-size arrays.
- Study notes: comments here are effectively the protocol specification and worth reading first; the code model is sender/receiver shared header-state plus delta encoding.
