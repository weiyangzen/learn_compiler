# Research: sources/bpf-next/sound/soc/sof/amd/acp-common.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/acp-common.c`
- Purpose: AMD-common SOF helpers for panic/oops dumping, machine-driver selection, SoundWire-based alternative machine matching, and the shared `snd_sof_dsp_ops`.
- Important symbols: `amd_sof_ipc_dump()`, `amd_sof_dump()`, `amd_sof_machine_select()`, and exported `sof_acp_common_ops`.
- Dependencies: ACP mailbox/register helpers, SOF core panic printers, Xtensa arch ops, ACPI machine tables, optional SoundWire AMD helpers.
- Integration role: central dispatch table wiring probe/remove, firmware load/run, IPC, PCM callbacks, PM, tracing, machine registration, debugfs regions, and probe-client registration.
- Risks/study notes: SoundWire machine selection mutates `mach->mach_params` in place; panic dump path depends on correct `debug_box`/`dsp_box` offsets being established before/after `FW_READY`.
