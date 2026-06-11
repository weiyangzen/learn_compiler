# Research: sources/bpf-next/drivers/soundwire/intel_bus_common.c

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/intel_bus_common.c`
- Purpose: shared Intel/Cadence bus sequencing for start/stop and bank switching across generations.
- Important symbols/config:
  - Startup variants: `intel_start_bus()`, `intel_start_bus_after_reset()`, `intel_start_bus_after_clock_stop()`.
  - Stop path: `intel_stop_bus()` optionally enters Cadence clock-stop, disables interrupts, powers links down, then toggles SHIM wake.
  - Bank switch helpers: `intel_pre_bank_switch()` arms sync for multi-link; `intel_post_bank_switch()` triggers `SYNCGO` only if any master still has `CMDSYNC` set.
- Dependencies/integration:
  - Called through hw-op wrappers from auxdevice PM and from SoundWire stream reconfiguration.
  - Uses Cadence primitives for reset, init, config update, clock restart/stop, interrupt control, and delayed enumeration work.
- Risks:
  - Error handling can leave mixed hardware state, especially if power-down succeeds after interrupt disable but wake programming fails.
  - `intel_post_bank_switch()` assumes shared SHIM state across masters and that only the first eligible master will issue `SYNCGO`.
- Study notes: this file is the shared protocol layer between generic stream/bank-switch logic and generation-specific SHIM implementations.
