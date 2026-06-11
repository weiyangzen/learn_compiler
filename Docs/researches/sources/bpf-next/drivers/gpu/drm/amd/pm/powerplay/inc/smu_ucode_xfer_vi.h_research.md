# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu_ucode_xfer_vi.h

Source group: `group-001594-04e97ddb1075`
Grouped report: `Docs/researches/groups/group-001594-04e97ddb1075_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu_ucode_xfer_vi.h`
Purpose: VI-generation SMU DRAM TOC format for microcode and metadata blobs.

Important symbols/configuration:
- `SMU_DRAMData_TOC_VERSION`, `SMU_MAX_ENTRIES`, `SMU_FB_SIZE_BYTES`, `SMU_DIGEST_SIZE_BYTES` define the container format limits.
- `UCODE_ID_*` enumerates firmware images and metadata payload classes; some IDs are sparse (`32+`) for later/auxiliary items.
- `struct SMU_Entry` describes one entry’s ID, version, image/meta addresses, size, flags, and register-entry count.
- `struct SMU_DRAMData_TOC` is the top-level header with fixed `entry[SMU_MAX_ENTRIES]`.

Dependencies:
- Endianness-sensitive layout via `#ifndef __BIG_ENDIAN`; field order changes depending on build target.
- Otherwise standalone.

Integration role:
- Driver/firmware share this TOC in DRAM when locating ucode images and associated metadata/register restore payloads.

Risks:
- Endianness branch means cross-architecture compatibility depends on both producer and consumer building with the same assumptions.
- `SMU_MAX_ENTRIES` is 12, but the ID list is larger; not all IDs fit simultaneously in one TOC.
- The packed meaning is implicit; there is no explicit `__packed`, so compiler ABI assumptions matter.

Study notes:
- Compare this with `smu_ucode_xfer_cz.h`: VI uses a fixed TOC/entry list, CZ uses task lists/jobs.
- `UCODE_FLAG_UNHALT_MASK` likely affects post-load firmware execution semantics.
