## `sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_cnfg.h`

Defines the MPI2/MPI2.5/MPI2.6 configuration-plane ABI for `mpt3sas`: config page headers, page-address encodings, config request/reply messages, and a very large catalog of config page payloads for manufacturing, IO unit, IOC, BIOS, RAID, SAS, enclosure, Ethernet, log, and PCIe domains. This is the core schema the driver uses to read/write controller state and topology.

Important symbols and configuration:
- `MPI2_CONFIG_PAGE_HEADER`, `MPI2_CONFIG_EXTENDED_PAGE_HEADER`, and `MPI2_CONFIG_REQUEST` / `MPI2_CONFIG_REPLY` are the common wire-format primitives.
- Page typing is split between `PageType` (`MPI2_CONFIG_PAGETYPE_*`) and `ExtPageType` (`MPI2_CONFIG_EXTPAGETYPE_*`), with per-page `*_PAGEVERSION` constants used as ABI/version guards.
- Page addressing is bitfield-driven (`MPI2_*_PGAD_FORM_*`, `*_MASK`, `*_SHIFT`), so callers construct `PageAddress` manually for RAID, SAS, Ethernet, PCIe switch/device/link, etc.
- Many payloads are variable-length via flexible arrays or compile-time maxima with runtime count fields (`NumPhys`, `NumSensors`, `NumGroups`, `NumLogEntries`, `NumElements`); the header comments explicitly require runtime length checks.
- Cross-generation deltas are embedded directly in macros and structs: `MPI25_*` and `MPI26_*` add SAS 12G/22.5G, PCIe/NVMe pages, newer power-management flags, enclosure flags, and PCIe 32 GT/s link rate.

Dependencies and integration role:
- Relies on external base types and unions not defined here, especially `U8/U16/U32/U64`, `MPI2_VERSION_UNION`, `MPI2_SGE_IO_UNION`, plus device-info macros referenced from `mpi2_sas.h`, `mpi2_pci.h`, and SGL/LUN macros from `mpi2.h`.
- This header is ABI-sensitive: users of these structs are expected to DMA or copy them directly to/from firmware-managed config pages, not reinterpret them loosely.

Risks:
- Layout correctness is critical; there is no packing annotation here, so correctness depends on the shared MPI type model matching firmware expectations.
- Several visible offset/comment inconsistencies are worth treating cautiously during study:
  - `MPI2_CONFIG_PAGE_BIOS_2.CurrentBootDevice` is commented at `0x58`, overlapping `CurrentBootDeviceForm`; likely a documentation/maintenance bug.
  - `MPI2_CONFIG_PAGE_SASIOUNIT16` lists both `NonFastPathRequestStarts` and `NonFastPathHostCompletions` at `0x30`.
  - PCIe Switch Page 1 has “Flags field” defines but no `Flags` member in the struct.
- The file mixes protocol generations in one namespace; using `MPI25_*`/`MPI26_*` fields on older hardware would be an integration mistake.

Study notes:
- Read this as a wire-schema reference, not algorithmic code.
- Start with the common header/request structs, then page-address macros, then only the page families relevant to a call path.
- Track flexible-array pages carefully: the runtime count fields are semantically part of the ABI contract.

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

## `sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_init.h`

Defines initiator-mode message ABIs for runtime SCSI operations: SCSI I/O requests/replies, task management requests/replies, and SCSI enclosure processor (SEP) requests/replies. This is the execution-path counterpart to the config schemas.

Important symbols and configuration:
- `MPI2_SCSI_IO_REQUEST` and `MPI25_SCSI_IO_REQUEST` are the main I/O submission formats for MPI2.0 vs MPI2.5/2.6. They include target handle, sense buffer address, SGL layout, LUN, control flags, and optional EEDP/DIF metadata.
- `MPI2_SCSI_IO_CDB_UNION` and `MPI25_SCSI_IO_CDB_UNION` allow either inline CDBs, EEDP-enhanced layouts, or SGE-based large-CDB indirection.
- Control/flag macros are dense and important:
  - `MPI2_SCSIIO_CONTROL_*` covers data direction, task/command priority, queue attribute, and TLR.
  - `MPI2_SCSIIO_EEDPFLAGS_*` and `MPI25_SCSIIO_EEDPFLAGS_*` define protection-information behavior.
  - `MPI25_SCSIIO_DMAFLAGS_*` encode how four SGL slots are interpreted for data/cache DIF/interleaved/host DIF flows.
- `MPI2_SCSI_IO_REPLY` returns transport/SCSI completion state plus transfer counts, response info, and MPI2.5+ EEDP observation fields.
- `MPI2_SCSI_TASK_MANAGE_REQUEST` / `REPLY` expose abort/reset/query task-management operations; `MPI2_SEP_REQUEST` / `REPLY` expose enclosure slot LED/status control.

Dependencies and integration role:
- Depends on common MPI base definitions for integer types, LUN encoding macros, SGE unions (`MPI2_SGE_*`, `MPI25_SGE_*`, `MPI2_IEEE_SGE_SIMPLE64`), and likely endianness annotations from kernel headers (`__be32` in `MPI2_SCSI_IO_CDB_EEDP32`).
- These messages are on the fast path between the Linux driver and controller firmware, so field semantics directly affect DMA, queueing, DIF/EEDP, and error handling.

Risks:
- This header is highly ABI-sensitive: offsets, union choices, and generation-specific request variants must match the controller exactly.
- MPI2.0 and MPI2.5 requests are similar but not identical; notable differences include `SGLFlags` vs `DMAFlags`, `EEDPBlockSize` width, and CDB/SGL union types. Mixing them would silently break request formatting.
- `MPI2_SCSI_IO_REPLY` reuses reserved MPI2.0 space for MPI2.5+ EEDP fields; consumers need generation awareness when interpreting trailing members.
- `__be32 PrimaryReferenceTag` is the clearest endianness-sensitive field in the file; callers need to preserve the required byte order.

Study notes:
- Study request/reply pairs together and map each control macro to its exact field.
- The most important split is between classic SCSI I/O, task management, and SEP control; they are separate firmware functions sharing similar MPI message framing.
- For protection-information work, trace the interaction among `EEDPFlags`, EEDP tag fields, DMA flags, and reply observation fields.
