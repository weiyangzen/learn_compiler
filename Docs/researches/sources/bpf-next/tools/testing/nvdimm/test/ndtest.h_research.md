# Research: sources/bpf-next/tools/testing/nvdimm/test/ndtest.h

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/nvdimm/test/ndtest.h`
- Purpose: shared type definitions for the `ndtest` synthetic NVDIMM driver.
- Important symbols: `struct ndtest_priv`, `struct ndtest_dimm`, `struct ndtest_mapping`, `struct ndtest_region`, `struct ndtest_config`, `struct ndtest_blk_mmio`.
- Dependencies: platform device and libnvdimm headers.
- Integration role: describes the in-memory topology/configuration model consumed by `ndtest.c`.
- Risks: fields like `u8 num_regions` / `u8 num_mappings` assume small topologies; ownership/lifetime rules are implicit rather than encoded.
- Study notes: `ndtest_region.range_index` surfaces into sysfs via the `papr/range_index` attribute.
