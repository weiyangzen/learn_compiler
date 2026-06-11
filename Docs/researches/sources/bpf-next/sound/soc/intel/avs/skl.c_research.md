# Research: sources/bpf-next/sound/soc/intel/avs/skl.c

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/skl.c`
- Purpose: Skylake/cAVS 1.5 platform interrupt, firmware logging, coredump, and DSP ops wiring.
- Important symbols: `avs_skl_ipc_interrupt()`, `avs_skl_dsp_interrupt()`, `avs_skl_enable_logs()`, `avs_skl_log_buffer_status()`, `avs_skl_coredump()`, and `avs_skl_dsp_ops`.
- Dependencies: CLDMA loader/interrupt support, message definitions, register macros, kernel coredump API, and generic logging helpers like `avs_dump_fw_log_wakeup()`.
- Integration role: legacy-generation platform backend where CLDMA and classic SKL IPC transport are used instead of newer MTL transport.
- Risks/study notes: D0ix toggling/set are explicitly unsupported and return benign values; log buffer handling assumes half-buffer switching based on firmware write pointer; coredump copies exactly `AVS_FW_REGS_SIZE` from SRAM register window.
