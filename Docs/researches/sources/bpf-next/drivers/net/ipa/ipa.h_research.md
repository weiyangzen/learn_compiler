# Research: sources/bpf-next/drivers/net/ipa/ipa.h

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa.h`
- Purpose: Top-level IPA driver state container tying GSI, IPA registers/memory, endpoint metadata, power, modem state, and setup orchestration together.
- Important symbols/configuration: `struct ipa` with embedded `struct gsi`, memory/table bookkeeping, endpoint state bitmaps, `channel_map`/`name_map`, modem/QMI fields, and the `ipa_setup()` declaration.
- Dependencies/integration: Aggregates `gsi.h`, `ipa_endpoint.h`, `ipa_mem.h`, `ipa_qmi.h`, and `ipa_version.h`; used by setup/config/command layers to access both hardware state and the GSI subsystem.
- Risks: Large shared state object with many coupled bitmaps and pointer maps; endpoint counts and maps must remain consistent with `ipa_data` and GSI channel initialization; several fields are only valid after specific init/config/setup stages.
- Study notes: For this subset, `struct ipa` matters mainly because `ipa_cmd.c` and GSI callbacks use `container_of(trans->gsi, struct ipa, gsi)` to climb back to IPA-global state.
