# Research: sources/bpf-next/drivers/md/dm-vdo/encodings.h

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/encodings.h`
Purpose: central ABI/on-disk format header for VDO metadata, journals, block map pages, slab depot/layout, and superblock component state. Important symbols: `version_number`/`packed_version_number`, `header`/`packed_header`, `volume_geometry`, `block_map_entry`, journal block/sector structs, slab journal structs, `vdo_component_states`, many `*_ENCODED_SIZE` constants, plus inline pack/unpack helpers and geometry/journal arithmetic helpers. Dependencies/integration: pulls kernel endian/CRC/UUID types plus local `numeric.h`, `constants.h`, `types.h`; this header is the contract other VDO code uses to serialize/validate disk state. Risks/study notes: many `__packed` structs and endian-sensitive bitfields mean layout correctness is critical; some encodings assume bounded widths (36-bit PBNs, 48-bit journal sequence in `packed_journal_point`), and helpers like `vdo_is_valid_location()` encode semantic invariants worth tracing before changing format versions.
