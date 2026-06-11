# Research: sources/bpf-next/sound/firewire/fireworks/fireworks_transaction.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireworks/fireworks_transaction.c`
- Purpose: Proprietary Fireworks response transport layer for both kernel-issued commands and userspace hwdep transaction traffic.
- Important symbols/configuration: Commands go to `MEMORY_SPACE_EFW_COMMAND`; responses arrive at `MEMORY_SPACE_EFW_RESPONSE`. `snd_efw_transaction_run()` waits on a per-transaction queue keyed by `seqnum + 1`. A global address handler demultiplexes kernel vs user responses by sequence-number range.
- Dependencies/integration: Works beneath `fireworks_command.c` and `fireworks_hwdep.c`; stores user responses into each device’s ring buffer via `copy_resp_to_buf()`. Driver init/exit register/unregister the global response handler.
- Risks: Response ring buffer overflow returns `RCODE_CONFLICT_ERROR` to the device and drops the frame. Kernel/user demux assumes kernel sequence numbers are strictly above the user maximum plus one.
- Study notes: This file is the clearest place to understand Fireworks’ custom transaction model and its coexistence with raw hwdep access.
