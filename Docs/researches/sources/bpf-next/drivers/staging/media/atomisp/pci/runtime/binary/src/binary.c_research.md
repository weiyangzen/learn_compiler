# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/binary/src/binary.c

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/binary/src/binary.c`
Central binary-selection and derived-geometry implementation. It initializes firmware binary metadata from `sh_css_blob_info`, computes internal resolutions/DVS envelopes/3A and shading grids, fills instantiated `ia_css_binary` structs, computes shading-table Bayer origin, filters candidate binaries against many capability constraints in `ia_css_binary_find()`, and exposes binary enumeration/cleanup helpers. Dependencies are broad: firmware blobs, ISP param allocation, VF/SDIS helpers, shading/BDS math, and many platform macros. Risks: heavy reliance on magic macros and global mutable lists (`all_binaries`, `binary_infos`), many candidate filters are order-sensitive, and some assumptions are explicitly described as hacks/TODOs.
