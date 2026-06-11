# Research: sources/bpf-next/sound/soc/sof/amd/acp.h

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/acp.h`
- Purpose: AMD ACP private ABI header for constants, register semantics, scratch/DMA layout structs, device state, and function prototypes.
- Important content: generation IDs, timeouts, reset/power bits, DMA/SHA constants, `scratch_ipc_conf`, `scratch_reg_conf`, `acp_dsp_stream`, `sof_amd_acp_desc`, `acp_dev_data`.
- Integration role: shared contract across all AMD source files and PCI wrappers; `sof_amd_acp_desc` is the key per-chip descriptor injected via `sof_dev_desc->chip_info`.
- Risks/study notes: layout structs encode DSP/host shared memory ABI; changing field order would break firmware communication.
