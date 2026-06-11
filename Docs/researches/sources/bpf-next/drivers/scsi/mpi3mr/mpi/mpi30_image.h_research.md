# Research: sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_image.h

Source group: `group-003235-6a576da3deeb`
Grouped report: `Docs/researches/groups/group-003235-6a576da3deeb_research.md`

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_image.h`

- Purpose: firmware image/container schema for MPI3 devices, covering component image headers, manifests, supported-device tables, encrypted-hash metadata, and auxiliary-processor images.
- Important symbols/configuration: `struct mpi3_component_image_header` is the main image header ABI with signatures, offsets, sizes, flags, versioning, hash exclusions, and chained-header support. `union mpi3_ci_manifest` multiplexes normal CI manifests and secure-boot manifests. `struct mpi3_extended_image_header` describes secondary image sections by type.
- Dependencies: uses `union mpi3_version_union` and little-endian scalar types from shared MPI headers. Firmware-update or validation code elsewhere must interpret these offsets and flags exactly.
- Integration role: this header is the basis for firmware packaging, compatibility checks, secure-boot validation, and parsing of multi-image flash layouts. The `supported_device`, encrypted hash, and diag authorization structures suggest the driver/firmware ecosystem supports product filtering and authenticated diagnostics.
- Risks: nearly everything is offset-based and format-version-sensitive, so bounds checking and integer validation are critical in consumers. There are several typo-like macro names (`MPI3_IMAGE_HASH_EXCUSION_NUM`, `ENVIROMENT`) that probably persist for compatibility; they are easy to mirror incorrectly in new code. Flexible-array structures (`manifest_elements[]`, `diagnostic_token[]`, variable public keys/signatures) make parser robustness especially important.
- Study notes: read the file as a flash-image schema. The top-level flow is component image header -> manifest(s) -> optional extended image sections. Security-related fields worth special attention are the certificate-chain/key-selection flags, `package_security_version`, and the newer ML-DSA algorithm IDs.
