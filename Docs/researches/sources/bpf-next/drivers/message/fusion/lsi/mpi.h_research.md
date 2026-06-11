# Research: sources/bpf-next/drivers/message/fusion/lsi/mpi.h

Source group: `group-002278-4edd9e645502`
Grouped report: `Docs/researches/groups/group-002278-4edd9e645502_research.md`

## `sources/bpf-next/drivers/message/fusion/lsi/mpi.h`
- Purpose: protocol/ABI header for LSI Fusion Message Passing Interface (MPI); defines controller register offsets, message headers, function codes, SGE layouts, status codes, and version constants.
- Key symbols/deps/integration: version macros (`MPI_VERSION_*`, `MPI_HEADER_VERSION_*`), IOC state/fault codes, doorbell/register offsets, request/reply header structs, function IDs, SGE structs/macros, and `MPI_IOCSTATUS_*` result codes; this is shared-definition infrastructure for Fusion driver code rather than an implementation unit.
- Risks/study notes: ABI sensitivity is very high here because layout and bit encodings are contract data; visible typedefs rely on external base types (`U8`, `U16`, `U32`, `U64`, `MPI_POINTER`) not defined in this file; if researching Fusion behavior, start here for the wire vocabulary, then map usages in the driver sources.
