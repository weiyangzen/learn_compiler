# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_messages_abi.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_messages_abi.h`
- Purpose/integration: Core HXG message grammar for all GuC exchanges: generic header, request/event forms, busy/retry/failure/response formats, and deprecated legacy masks.
- Key symbols/deps/risks: The important contract is encoded in `GUC_HXG_MSG_*`, `GUC_HXG_REQUEST_MSG_*`, `GUC_HXG_RESPONSE_MSG_*`, and related type values. This header underpins MMIO, CTB, self-config, and proxy code, so bitfield drift would cascade across the whole GuC stack.
