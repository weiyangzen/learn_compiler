# Research: sources/bpf-next/drivers/soundwire/stream.c

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/stream.c`
- Purpose: generic SoundWire stream state machine and bus/port programming logic for masters and slaves.
- Important symbols/config:
  - Global frame geometry tables: `sdw_rows[]`, `sdw_cols[]`, with index helpers.
  - Port programming: `sdw_program_slave_port_params()`, `_sdw_program_slave_port_params()`, `sdw_program_master_port_params()`.
  - Stream state transitions: `sdw_prepare_stream()`, `sdw_enable_stream()`, `sdw_disable_stream()`, `sdw_deprepare_stream()` and their internal `_sdw_*` helpers.
  - Bank switching: `sdw_bank_switch()`, `sdw_ml_sync_bank_switch()`, `do_bank_switch()` with optional multilink deferred transfer.
  - Runtime graph management: allocation/configuration/free of `sdw_stream_runtime`, `sdw_master_runtime`, `sdw_slave_runtime`, and per-port runtimes; public add/remove master/slave APIs.
- Dependencies/integration:
  - This is the core logic controller drivers plug into through `sdw_master_ops`, `sdw_master_port_ops`, `compute_params`, and low-level read/write helpers.
  - ALSA helpers `sdw_startup_stream()` / `sdw_shutdown_stream()` bridge PCM substreams to SoundWire streams.
- Risks:
  - State machine is strict; wrong call ordering returns `-EINVAL`.
  - Multilink bank switch holds multiple bus locks and message locks; ordering is carefully chosen to avoid deadlock.
  - Some restore/error handling only restores the last copied `bus->params`, so failures during multi-bus prepare deserve close reading.
  - BPT exclusivity is enforced via per-bus stream refcounts.
- Study notes: this is the most important generic file for understanding SoundWire behavior. Controller drivers mostly supply transport-specific hooks; stream.c orchestrates configuration, bank switching, prepare/enable/disable/deprepare, and runtime object ownership.
