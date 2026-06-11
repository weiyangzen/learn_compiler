# Research: sources/bpf-next/lib/pldmfw/pldmfw.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/pldmfw/pldmfw.c`
Purpose: parser and orchestration engine for PLDM firmware package images used to update a device via caller-supplied PLDM operations.
Important symbols: `struct pldmfw_priv` tracks parse state, lists of parsed `records` and `components`, offsets, header metadata, and the matching device record; parsing pipeline is `pldm_parse_header()` -> `pldm_parse_records()` -> `pldm_parse_components()` -> `pldm_verify_header_crc()`; matching/update pipeline is `pldm_find_matching_record()` -> `pldm_send_package_data()` -> `pldm_send_component_tables()` -> `pldm_flash_components()` -> `pldm_finalize_update()`; exported helpers are `pldmfw_op_pci_match_record()` and `pldmfw_flash_image()`.
Dependencies: firmware blobs, CRC32, PCI matching, unaligned little-endian reads, list management, bitmap helpers, and public `struct pldmfw` / `struct pldmfw_ops`.
Integration role: shared library that validates DSP0267-style package structure, picks the relevant device record, then delegates transport/programming details to the embedding driver.
Risks: parsing is offset-based and must reject malformed lengths carefully; component filtering in single-component mode skips non-matching components but still parses them; all parsed string/data pointers alias the firmware blob, so lifetime must not exceed `fw`.
Study notes: this code is strict about structural bounds and header CRC, but descriptor semantic validation is intentionally limited to known TLV length checks; `pldmfw_op_pci_match_record()` treats zero descriptor values as wildcards.
