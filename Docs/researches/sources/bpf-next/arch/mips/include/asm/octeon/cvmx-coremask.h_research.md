# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-coremask.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-coremask.h`
- Purpose: tiny core bitmap utility for up to `1024` MIPS cores, including sparse numbering environments such as CN78XX multi-node systems.
- Important symbols: `CVMX_MIPS_MAX_CORES`, `CVMX_COREMASK_ELTSZ`=`64`, `CVMX_COREMASK_BMPSZ`; `struct cvmx_coremask` stores `u64 coremask_bitmap[16]`; inline helpers implement `is_core_set`, `copy`, `set64`, and `clear_core`.
- Dependencies/integration: uses `u64`, `uint64_t`, `bool`, and `memcpy`; intended to be included by initialization/role-selection code that needs architecture-visible core IDs.
- Risks/study notes: there is no bounds checking on `core`, so callers must validate indices; only lower 64 bits are writable via `cvmx_coremask_set64`, making it a convenience helper rather than a full initializer.
