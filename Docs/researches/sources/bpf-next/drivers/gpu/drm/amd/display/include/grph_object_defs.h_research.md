# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/grph_object_defs.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/grph_object_defs.h`
Purpose: shared enums/constants for graphics objects, connectors, transmitters, sync sources, and board layout metadata.

Important symbols/configuration: `enum hpd_source_id`, `enum channel_id`, `enum transmitter`, `enum sync_source`, connector physical size/layout types, and board slot/connectors layout structs.

Dependencies/integration: includes `grph_object_id.h`; provides common identifiers used across display topology, GPIO sync routing, and BIOS parsing.

Risks: `DECODE_CHANNEL_ID` is macro-based stringification with repeated evaluation risk if passed expressions; sync-source enum mixes controllers, GSL groups, GSL IOs, regular IOs, and special cases into one space.

Study notes: useful as the “wiring vocabulary” between BIOS object discovery and runtime routing.
