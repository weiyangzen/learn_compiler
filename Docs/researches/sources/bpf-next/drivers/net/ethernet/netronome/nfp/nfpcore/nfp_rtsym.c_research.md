# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_rtsym.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_rtsym.c`
- Purpose: loads the firmware runtime symbol table and provides typed symbol lookup/read/write/map helpers.
- Important symbols/configuration: on-device `struct nfp_rtsym_entry` plus in-memory `struct nfp_rtsym_table`; `nfp_rtsym_table_read()` gets MIP metadata then loads symbol/string tables from MU DRAM; `nfp_rtsym_to_dest()` converts symbol encoding into a CPP destination/address, including EMU-cache direct-access fixups; scalar and bulk access helpers enforce bounds and type checks.
- Dependencies/integration: depends on MIP/NFFW helpers for table discovery and on generic CPP I/O for symbol access. Mapping uses `nfp_cpp_map_area()`.
- Risks: only object symbols are directly addressable; ABS symbols are treated specially, and unknown negative target encodings are rejected. String offsets are modulo `strtab_size`, so corrupted symbol tables could alias names.
- Study notes: this is the bridge from firmware symbol metadata to driver-readable/writable control blocks like the NIC DCB table.
