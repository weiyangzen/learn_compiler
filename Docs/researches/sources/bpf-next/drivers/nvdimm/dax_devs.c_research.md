# Research: sources/bpf-next/drivers/nvdimm/dax_devs.c

Source group: `group-002930-66481af8ca0f`
Grouped report: `Docs/researches/groups/group-002930-66481af8ca0f_research.md`

## `sources/bpf-next/drivers/nvdimm/dax_devs.c`
- Implements the `nd_dax` personality device wrapper around `nd_pfn` infrastructure for device-dax style namespace claims.
- Important symbols are `nd_dax_alloc`, `nd_dax_create`, `nd_dax_probe`, `to_nd_dax`, and `is_nd_dax`; it reuses `nd_pfn` attribute groups and validation paths. Dependencies are mostly on `pfn` code and namespace claim helpers.
- Integration role is lightweight: allocate/register dax claim devices and validate them against namespace metadata. Study notes: the code deliberately reuses `nd_pfn` embedding and devinit paths, so understanding dax setup requires following PFN helpers not shown here; cleanup symmetry with attach/detach is straightforward but claim-class checks are strict.
