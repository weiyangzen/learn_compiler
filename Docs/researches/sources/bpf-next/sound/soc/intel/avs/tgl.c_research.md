# Research: sources/bpf-next/sound/soc/intel/avs/tgl.c

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/tgl.c`
- Purpose: Tiger Lake specific DSP ops assembly plus base-firmware configuration of crystal frequency and bus hardware ID.
- Important symbols: `avs_tgl_set_xtal_freq()` uses CPUID leaf `0x15`; `avs_tgl_config_basefw()` sends `AVS_FW_CFG_XTAL_FREQ_HZ` and `AVS_FW_CFG_BUS_HARDWARE_ID`; `avs_tgl_dsp_ops`.
- Dependencies: PCI device fields, CPUID helpers, IPC config setter from `messages.c`, and shared ICL/CNL/APL ops.
- Integration role: platform-specific initialization layer for TGL and related HDA transport generations.
- Risks/study notes: only main core operations are allowed; XTAL setup is intentionally best-effort if CPUID data is unavailable; basefw configuration uses variadic TLV setter, so packing must match firmware expectations exactly.
