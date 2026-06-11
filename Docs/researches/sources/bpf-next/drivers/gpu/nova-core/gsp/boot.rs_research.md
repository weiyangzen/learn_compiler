# Research: sources/bpf-next/drivers/gpu/nova-core/gsp/boot.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/gsp/boot.rs`
- Purpose: orchestrates full GSP bring-up: VBIOS read, FB layout creation, FWSEC-FRTS execution, SEC2 booter load, GSP Falcon startup, sequencer run, and final init/info RPCs.
- Important symbols: `run_fwsec_frts`, `Gsp::boot`.
- Dependencies: VBIOS parser, `FbLayout`, `FwsecFirmware`/`FwsecFirmwareWithBl`, `BooterFirmware`, `GspFirmware`, command queue commands, `GspSequencer`, Falcon helpers.
- Integration role: this is the end-to-end boot flow tying together almost every other file in the subset.
- Risks: many sequential hardware/firmware stages, each with hard failure paths. WPR2 existence/address checks are explicit and will abort if GPU state is not clean. Mailbox results are treated as opaque status codes.
- Study notes: boot order matters: create WPR2 first via FWSEC-FRTS, then use SEC2 booter to load GSP firmware, then wait for GSP RISC-V activation and run CPU sequencer.
