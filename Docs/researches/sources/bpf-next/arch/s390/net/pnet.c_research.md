# Research: sources/bpf-next/arch/s390/net/pnet.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/net/pnet.c`
- Purpose: obtain per-port PNET IDs from s390 network devices for topology/broadcast-domain identification.
- Important symbols: `pnet_ids_by_device()` supports ccwgroup and PCI devices; exported `pnet_id_by_dev_port()` returns one 16-byte port identifier.
- Dependencies/config: depends on ccwgroup utility strings, zPCI utility strings, and EBCDIC-to-ASCII conversion.
- Integration role: small cross-subsystem helper used by networking or device code that wants physical-network identity hints.
- Risks: unsupported device types return `-EOPNOTSUPP`; zero-filled port IDs are treated as absent. Caller must provide adequate output buffer.
- Study notes: utility string capacity covers up to 4 ports × 16 bytes.
