# Research: sources/bpf-next/drivers/iommu/intel/pasid.h

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/intel/pasid.h`
Purpose: Bitfield and helper header for scalable-mode PASID directory/table entries plus public PASID-management prototypes.

Important symbols/configuration: `struct pasid_dir_entry`, `struct pasid_entry`, `struct pasid_table`, `PASID_*` constants, translation types `PASID_ENTRY_PGTT_*`, and inline mutators like `pasid_set_domain_id()`, `pasid_set_slptr()`, `pasid_set_flptr()`, `pasid_set_present()`, `pasid_clear_present()`, `pasid_set_ssade()`, and fault/snoop helpers.

Dependencies/integration/risks/study notes: This file encodes VT-d hardware layout assumptions directly into inline bit operations and memory ordering (`dma_wmb()` around present-bit transitions). Reused by SVA, nested, and ordinary paging flows; any field definition error would corrupt hardware-visible state system-wide. Best study path is to map each helper to the callers in `pasid.c`.
