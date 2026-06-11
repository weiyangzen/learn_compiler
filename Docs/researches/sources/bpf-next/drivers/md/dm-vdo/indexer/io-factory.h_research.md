# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/io-factory.h

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/io-factory.h`
- Purpose: declares opaque I/O factory and buffered reader/writer interfaces.
- Important symbols: `UDS_BLOCK_SIZE = 4096`, `SECTORS_PER_BLOCK`, and the constructor/destructor/read/write/flush APIs.
- Integration/risk: block size is a hard constant shared by layout and storage code; any format assumption elsewhere ultimately depends on this header.
