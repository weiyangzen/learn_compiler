# Research: sources/bpf-next/drivers/message/fusion/lsi/mpi_ioc.h

Source group: `group-002280-82b6118864cc`
Grouped report: `Docs/researches/groups/group-002280-82b6118864cc_research.md`

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_ioc.h`
- Purpose: primary MPI control-plane header for IOC init/facts, port facts/enable, asynchronous events, and firmware download/upload message formats. It is the core wire-layout contract between host driver and LSI IOC firmware.
- Important symbols: `MSG_IOC_INIT`, `MSG_IOC_FACTS_REPLY`, `MSG_PORT_FACTS[_REPLY]`, `MSG_EVENT_NOTIFY[_REPLY]`, many `EVENT_DATA_*` payload structs, `MSG_FW_DOWNLOAD[_REPLY]`, `MSG_FW_UPLOAD[_REPLY]`, `MPI_FW_HEADER`, and `MPI_EXT_IMAGE_HEADER`. Capability and reason-code defines are extensive and encode firmware/feature discovery.
- Dependencies: relies on fixed-width aliases like `U8/U16/U32/U64` and `MPI_POINTER`; also on scatter-gather types such as `SGE_SIMPLE_UNION`, `SGE_MPI_UNION`, `SGE_IO_UNION` that are not visible here. Flexible-array style payloads appear in `MSG_EVENT_NOTIFY_REPLY::Data[]`.
- Integration role: every higher-level transport/path in this directory depends on these common IOC status, event, and firmware mechanisms. `IOCLogInfo` values defined elsewhere are consumed by the reply structs here.
- Risks: strict struct packing/order matters; several comments/offset annotations visibly drift from field order in places, so consumers should trust the actual declaration order, not offset comments. `U64` fields are protocol words, not necessarily native `uint64_t`. Many obsolete/reserved fields remain for backward compatibility, which raises version-skew risk.
- Study notes: map event IDs to the corresponding `EVENT_DATA_*` struct; track `IOCCapabilities`, `IOCExceptions`, and firmware image type enums since they gate supported operations. `MPI_FW_HEADER` is effectively an on-flash binary header schema.
