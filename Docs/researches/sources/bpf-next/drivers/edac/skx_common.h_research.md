# Research: sources/bpf-next/drivers/edac/skx_common.h

Source group: `group-001283-0c6df3c9a6c0`
Grouped report: `Docs/researches/groups/group-001283-0c6df3c9a6c0_research.md`

## `sources/bpf-next/drivers/edac/skx_common.h`
- Purpose: shared ABI/header for Skylake and Intel 10nm server EDAC drivers. It defines common constants, data structures, resource-description schema, and exported helper prototypes.
- Important symbols/config: `struct skx_dev` is the top-level per-socket container with flexible-array `imc[]`; `struct res_config` abstracts per-platform topology and register layout; `struct decoded_addr` is the cross-stage error decode record; `GET_BITFIELD`, `IS_DIMM_PRESENT`, `MCACOD_*`, and `enum error_source` encode recurring bitfield and MCE semantics.
- Dependencies/integration: this header bridges platform-specific front-ends (`skx_base.c`, future i10nm/spr/gnr/imh code) to the shared library in `skx_common.c`, and to EDAC/MCE kernel types.
- Risks: `struct res_config` is a dense union mixing PCI-based and MMIO-based controller descriptions; misuse of type-specific fields would be easy. Array sizing (`NUM_CHANNELS`, `NUM_DIMMS`) is compile-time max-based, so code must respect per-controller runtime counts.
- Study notes: read this first to understand naming: physical MC index vs logical MC index (`mc_mapping`), 1LM vs 2LM, and how `decoded_addr` accumulates progressively richer location data.
