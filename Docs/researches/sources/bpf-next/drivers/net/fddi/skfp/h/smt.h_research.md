# Research: sources/bpf-next/drivers/net/fddi/skfp/h/smt.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/smt.h`
- Purpose/integration: SMT 6.1/7.2 wire-format definitions for headers, parameters, and common management/RAF frames.
- Important symbols/deps: `struct smt_header`, parameter structs `smt_p_*`, frame structs like `smt_nif`, `smt_sif_config`, `smt_ecf`, `smt_rdf`, and RAF-specific `smt_sba_*`; parameter IDs/meanings here are consumed by ESS and generic SMT builders/parsers.
- Risks/study notes: layout/alignment is protocol-critical; many comments note padding and swap-string expectations; RAF parameter structs use path-index and payload/overhead fields that interact with special endian handling in PMF/ESS code.
