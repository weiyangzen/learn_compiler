# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/gsc_command_header_abi.h

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/gsc_command_header_abi.h`
- Purpose: defines the packed top-level GSC/HECI message header used by xe firmware-facing command protocols.
- Important symbols: `struct intel_gsc_mtl_header`, `GSC_HECI_VALIDITY_MARKER`, `MTL_GSC_HEADER_VERSION`, `GSC_OUTFLAG_MSG_PENDING`, `GSC_INFLAG_MSG_CLEANUP`.
- Dependencies/integration: ABI-only header using `linux/types.h`; consumed by GSC command code needing exact wire layout and bit semantics.
- Risks/study notes: `message_size` only uses lower 20 bits and `flags` multiplexes status/extension/cleanup bits, so callers must mask carefully. `__packed` is required ABI behavior.
