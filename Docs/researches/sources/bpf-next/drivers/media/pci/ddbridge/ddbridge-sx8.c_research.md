# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-sx8.c

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-sx8.c`
- Purpose: frontend implementation for MAX SX8 MCI DVB-S/S2/S2X hardware.
- Important symbols: `struct sx8_base` tracks shared tuner/demod/LDPC/IQ resource allocation; `struct sx8` holds per-frontend state; core operations `start()`, `start_iq()`, `stop()`, `read_status()`, `set_parameters()`, `set_input()`, `release()`; exported config `ddb_max_sx8_cfg`.
- Resource model: supports up to 4 tuners and 8 demods, with explicit admission control based on aggregate LDPC bitrate (`MAX_LDPC_BITRATE`) and special handling for IQ/direct modes. `tuner_lock` serializes resource allocation across all instances on the shared base.
- Integration: plugs into generic MCI attach from `ddbridge-mci.c` and MAX SEC wrappers from `ddbridge-max.c`.
- Risks/study notes: this file embeds scheduling policy, not just tuning. Locking and accounting in `used_ldpc_bitrate`, `demod_in_use`, and `tuner_use_count` are central to correctness; if they drift, demod admission or cleanup will misbehave.
