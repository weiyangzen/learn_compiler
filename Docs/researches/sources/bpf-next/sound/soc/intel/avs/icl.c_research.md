# Research: sources/bpf-next/sound/soc/intel/avs/icl.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/icl.c`
Purpose: Ice Lake family DSP specializations, mainly logging and a custom base-firmware load path that holds an extra capture stream open to avoid low-power entry during load. Key symbols are `avs_icl_enable_logs()`, MEMWND2 slot parsing (`avs_icl_slot_offset()` / `avs_icl_log_buffer_offset()`), D0ix policy hooks, and `avs_icl_load_basefw()`. Dependencies include debugfs-enabled log IPC formats, HDA ext stream APIs, and CNL-style interrupt handling reused via `avs_cnl_dsp_interrupt`. Integration role: supplies `avs_icl_dsp_ops` used by ICL/JSL-like descriptors in `core.c`. Risks/study notes: the MEMWND2 layout and magic slot IDs are firmware ABI; any mismatch there silently breaks debug logging.
