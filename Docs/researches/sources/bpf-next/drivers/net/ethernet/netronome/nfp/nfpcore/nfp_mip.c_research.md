# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_mip.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_mip.c`
- Purpose: reads the firmware MIP header and exposes its metadata, especially symbol and string table locations.
- Important symbols/configuration: `struct nfp_mip` fixed on-device layout; signature/version checks in `nfp_mip_try_read()`; `nfp_mip_open()` loads the first MIP located via NFFW; `nfp_mip_symtab()` and `nfp_mip_strtab()` expose table addresses/sizes.
- Dependencies/integration: depends on `nfp_nffw_info_open()/mip_first()` to locate firmware metadata, and on generic CPP reads.
- Risks: only MIP version 1 is accepted. The code trusts the NFFW-selected MIP location once signature/version match, so later consumers must still validate dependent tables.
- Study notes: this is the handoff from firmware metadata discovery to runtime symbol-table loading.
