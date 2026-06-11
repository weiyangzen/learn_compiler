# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nffw.h

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nffw.h`
- Purpose: public interface for NFFW/MIP/RTSYM helpers.
- Important symbols/configuration: declarations for NFFW open/close/MIP lookup, MIP metadata accessors, RTSYM structures and APIs, and special RTSYM target encodings such as LMEM and EMU cache.
- Dependencies/integration: ties firmware metadata code to symbol-table consumers elsewhere in the driver.
- Risks/study notes: this header is the public ABI for runtime symbol access; the `struct nfp_rtsym` fields define how symbol location/type/domain are surfaced to users.
