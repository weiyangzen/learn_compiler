# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_communication_mmio_abi.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_communication_mmio_abi.h`
- Purpose/integration: Describes the MMIO scratch-register transport used before CTB comes up and for a few setup commands.
- Key symbols/deps/risks: The single concrete constant is `GUC_MAX_MMIO_MSG_LEN = 4`, matching the small HXG payload capacity noted in comments. This file is mostly documentation glue tying MMIO transport to HXG message format.
