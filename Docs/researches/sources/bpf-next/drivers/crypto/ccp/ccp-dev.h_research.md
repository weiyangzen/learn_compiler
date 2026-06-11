# Research: sources/bpf-next/drivers/crypto/ccp/ccp-dev.h

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-dev.h`
Purpose: core internal header for CCP device driver and engine abstraction. Important symbols: register offsets/bitfields for v3/v5, queue/device structs, `struct ccp_op`, memory descriptors, v5 descriptor layout, `struct ccp_actions`, function prototypes, exported `ccpv3/ccpv5*` data. Dependencies: SP core header, DMA/hwrng/dmaengine kernel APIs, `linux/ccp.h`. Integration role: defines the common representation that lets crypto/DMA frontends build generic CCP commands and version-specific backends execute them. Risks/study notes: many hardware constants are encoded directly here; struct layout and packed DMA info are ABI-critical; note alias `CCP_MEMTYPE_LSB` to `CCP_MEMTYPE_KSB` relies on external enum naming.
