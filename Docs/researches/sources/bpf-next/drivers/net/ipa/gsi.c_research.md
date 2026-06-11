# Research: sources/bpf-next/drivers/net/ipa/gsi.c

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/gsi.c`
- Purpose: Core GSI runtime for IPA, covering ring management, channel/event-ring programming, interrupt handling, command submission, suspend/resume, and the bridge between hardware completions and `gsi_trans` lifecycle.
- Important symbols/configuration: `struct gsi_event`, `union gsi_channel_scratch`, command/interrupt constants, state-machine helpers (`gsi_channel_*_command`, `gsi_evt_ring_*_command`), ring helpers (`gsi_ring_virt`, `gsi_ring_index`, doorbells), ISR stack (`gsi_isr_*`), setup/teardown (`gsi_init`, `gsi_setup`), and channel programming logic that branches on IPA version.
- Dependencies/integration: Depends on register descriptions (`gsi_reg.h`, `reg.h`), transaction core (`gsi_trans.*`), IPA config (`ipa_data.h`), and callbacks into IPA/network integration (`ipa_gsi_*`, `ipa_cmd_pool_*`, NAPI). The `ipa_gsi_endpoint_data[]` tables from `ipa_data-v*.c` are the direct input to `gsi_channel_init()`.
- Risks: Command completion uses one shared `completion`, so the “one command at a time” locking discipline is essential; many paths rely on modulo ring arithmetic correctness; `gsi_channel_init()` unwind appears to call `gsi_channel_exit_one(&gsi->channel[data->channel_id])` instead of indexing `data[i]`, which looks like a visible cleanup bug; event-to-transaction lookup failures return early and may leave hardware progress unacknowledged.
- Study notes: Key version pivots are IPA v4.0 suspend/start behavior, v4.2 modem-channel generic commands, v4.5 channel-type encoding, v4.9 `DB_IN_BYTES`, and v5.0 moving event-ring index programming from `CH_C_CNTXT_0` to `CH_C_CNTXT_1`.
