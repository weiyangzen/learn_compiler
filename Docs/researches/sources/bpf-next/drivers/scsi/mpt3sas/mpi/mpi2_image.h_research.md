# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_image.h

Source group: `group-003240-e90f9eb9bccd`
Grouped report: `Docs/researches/groups/group-003240-e90f9eb9bccd_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_image.h`

Defines firmware/component image metadata formats for MPI2.6-era controllers: top-level firmware headers, component image headers, extended image headers, flash layout data, supported-device tables, init image footer signatures, and encrypted-hash metadata. Its role is firmware packaging/validation rather than runtime I/O.

Important symbols and configuration:
- `MPI2_FW_IMAGE_HEADER` is the primary firmware header with signatures, multiple version fields, vendor/product/protocol capability identifiers, image chaining (`NextImageHeaderOffset`), checksum, boot flags, and embedded name strings.
- `MPI26_COMPONENT_IMAGE_HEADER` is the per-component container for load/start addresses, flash placement, version-string offsets, CRC, compression flag, hash exclusions, and chained image headers.
- `MPI2_EXT_IMAGE_HEADER` plus `MPI2_EXT_IMAGE_TYPE_*` classify non-core payloads such as firmware, NVDATA, flash layout, supported devices, encrypted hash, RDE, and PBLP.
- `MPI2_FLASH_LAYOUT_DATA` / `MPI2_FLASH_LAYOUT` / `MPI2_FLASH_REGION` model flash partitioning; `MPI2_FLASH_REGION_*` enumerates region purposes including firmware, BIOS, MFG info, controller config, CPLD, and coredump.
- `MPI25_ENCRYPTED_HASH_DATA` / `MPI25_ENCRYPTED_HASH_ENTRY` encode secure-image metadata, with MPI2.5 vs MPI2.6 algorithm enums for hash/encryption types.

Dependencies and integration role:
- Depends on `MPI2_VERSION_UNION` and fixed-width MPI integer typedefs from the common MPI headers.
- Intended for tooling/firmware-loader paths that inspect raw flash images or component bundles and need exact field offsets; the file publishes explicit offset macros for that purpose.

Risks:
- `MPI2_FW_IMAGE_HEADER` contains obvious overlapping offset comments and duplicated semantic slots:
  - `VendorNameWhat` and `PackageNameWhat` are both commented at `0x88`.
  - `VendorName` and `PackageName` are both commented at `0x8C`.
  This looks like a spec/header maintenance artifact and should be verified before using those fields directly.
- The structs assume exact 0x100-byte header sizing (`MPI2_FW_HEADER_SIZE`, `MPI26_IMAGE_HEADER_SIZE`); any compiler-layout mismatch would corrupt parsing.
- Secure-image parsing must respect algorithm version/size masks (`MPI26_HASH_ALGORITHM_VER_MASK`, `MPI26_HASH_ALGORITHM_SIZE_MASK`) rather than treating values as flat enums.

Study notes:
- Focus first on signature constants and chaining offsets; those define how a parser discovers and classifies embedded images.
- The flash layout and supported-device sections are variable-length and explicitly require runtime count validation.
- The header is mostly a binary format map; there is little behavior here beyond field interpretation rules.
