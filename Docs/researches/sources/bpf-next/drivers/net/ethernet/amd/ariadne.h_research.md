# Research: sources/bpf-next/drivers/net/ethernet/amd/ariadne.h

Source group: `group-002386-a482205d3fbf`
Grouped report: `Docs/researches/groups/group-002386-a482205d3fbf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/ariadne.h`
Purpose/integration: Register/descriptor definition header for Ariadne’s Am79C960 plus the unrelated MC68230 block present on the board; it provides swapped CSR/ISACSR values, RX/TX flag bits, board offsets, and the shared-memory layout assumptions used by `ariadne.c`. This is the authoritative hardware map for that driver.
Risks/study notes: Comments explicitly warn that values are already byte-swapped and that RAM should be accessed as words, so endianness mistakes here would corrupt every CSR/RMD/TMD operation. The header is dense but useful as a compact reference for classic PCnet-ISA register semantics.
