# Research: sources/bpf-next/sound/soc/sof/intel/telemetry.c

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/intel/telemetry.c`
- Purpose: parse IPC4 telemetry debug slot data and convert it into standard Xtensa oops/stack dumps.
- Important symbols: `sof_ipc4_intel_dump_telemetry_state()`, local `invalid_slot_msg`, allocation of `sof_ipc4_telemetry_slot_data`, `xtensa_arch_block`, and synthesized `snd_sof_ipc_dsp_oops_xtensa`.
- Dependencies: uses IPC4 debug-slot lookup, mailbox reads, Xtensa dump constants/types, and common crash dump helpers `sof_oops()` / `sof_stack()`.
- Integration role: bridges Intel IPC4 telemetry format into the generic SOF crash-dump machinery so failures can be reported uniformly.
- Risks: parsing is defensive but assumes the slot contains an Xtensa-style core dump with exact separators/header IDs/SOC ID. If firmware format drifts, dumps will be rejected rather than partially decoded.
- Study notes: the function is linear and validation-heavy; it is effectively a format adapter from telemetry mailbox bytes to `snd_sof_ipc_dsp_oops_xtensa`.
