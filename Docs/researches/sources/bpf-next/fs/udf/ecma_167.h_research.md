# Research: sources/bpf-next/fs/udf/ecma_167.h

Source group: `group-003679-6c6927028da1`
Grouped report: `Docs/researches/groups/group-003679-6c6927028da1_research.md`

## `sources/bpf-next/fs/udf/ecma_167.h`
- Raw spec header for ECMA-167/UDF on-media structures, constants, and bitfields.
- Important ABI structures include `tag`, `lb_addr`, `short_ad`, `long_ad`, `ext_ad`, `fileEntry`, `extendedFileEntry`, `fileIdentDesc`, `spaceBitmapDesc`, `logicalVolIntegrityDesc`, and the volume/partition descriptors.
- Dependencies are minimal (`linux/types.h`), which is appropriate because this is a binary-layout header rather than behavioral code.
- Integration role: every parser/writer in UDF depends on these packed definitions to interpret disc metadata and allocation descriptors.
- Risks: consumers must honor little-endian fields, packed layout, flexible-array tails, and encoded length/type fields (`EXT_LENGTH_MASK`, `EXT_TYPE_MASK`). Mis-sized or unchecked accesses would become on-disk corruption bugs.
- Study notes: extent types live in the top two bits of extent lengths; descriptor tags carry both checksum and CRC; `ICBTAG_FLAG_AD_*` selects the allocation descriptor format used by inode/extents.
