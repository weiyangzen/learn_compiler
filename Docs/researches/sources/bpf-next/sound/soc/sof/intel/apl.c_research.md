# Research: sources/bpf-next/sound/soc/sof/intel/apl.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/apl.c`
- Purpose: Apollo Lake / Gemini Lake HDA platform specialization layered on top of shared HDA ops.
- Important symbols: global mutable `struct snd_sof_dsp_ops sof_apl_ops`; `sof_apl_ops_init()` clones `sof_hda_common_ops` then patches IPC3 vs IPC4 callbacks; `apl_chip_info` describes core count, IPC registers, SSP layout, quirks, and platform string `"apl"`.
- Dependencies: relies on shared HDA helpers from `hda.h` and common SOF IPC4 state from `ipc4-priv.h`; IPC4 mode allocates `struct sof_ipc4_fw_data`, sets manifest offset `SOF_MAN4_FW_HDR_OFFSET`, trace type `SOF_IPC4_MTRACE_INTEL_CAVS_1_5`, and library loader callback.
- Integration role: runtime init decides whether APL behaves like legacy IPC3 or IPC4, then registers DAI ops and debugfs BAR mappings for the rest of the stack.
- Risks/study notes: `sof_apl_ops` is global state mutated per-device init, so review for multi-device/thread-safety assumptions; `sdev->private` allocation only happens for IPC4 and must be freed by the matching teardown path elsewhere.
