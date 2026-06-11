# Research: sources/bpf-next/lib/pldmfw/pldmfw_private.h

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/pldmfw/pldmfw_private.h`
Purpose: private on-disk layout definitions and traversal macros for PLDM firmware package parsing.
Important symbols: packed structs `__pldm_header`, `__pldmfw_record_info`, `__pldmfw_desc_tlv`, `__pldmfw_record_area`, `__pldmfw_component_info`, and `__pldmfw_component_area`; constants `pldm_firmware_header_id`, `PACKAGE_HEADER_FORMAT_REVISION`, and `PLDM_TIMESTAMP_SIZE`; iteration/traversal macros `pldm_first_*`, `pldm_next_*`, and `pldm_for_each_*`.
Dependencies: UUID and unaligned little-endian access conventions.
Integration role: internal ABI contract between the firmware blob format and `pldmfw.c`; it keeps low-level packed-structure details out of the public interface.
Risks: all multi-byte fields are potentially unaligned and must use `get_unaligned_le*`; iteration macros trust the caller to have validated lengths/counts.
Study notes: these structs deliberately model only the fixed prefix of variable-length records; the comments describe how trailing variable data is laid out.
