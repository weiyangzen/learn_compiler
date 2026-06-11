# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_communication_ctb_abi.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_communication_ctb_abi.h`
- Purpose/integration: ABI for GuC CT buffer transport, including descriptor structure, generic CTB message header, and HXG-over-CTB framing.
- Key symbols/deps/risks: `struct guc_ct_buffer_desc` is fixed at 64 bytes via `static_assert`; macros define head/tail/status bits and header fields like fence, format, and payload length. This is foundational binary-tooling surface for CTB producers/consumers, so dword counts and ring semantics matter more than C logic.
