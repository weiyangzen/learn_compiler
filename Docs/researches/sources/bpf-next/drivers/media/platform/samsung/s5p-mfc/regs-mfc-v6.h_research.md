# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v6.h

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v6.h`
- Purpose: main MMIO/ABI definition file for MFC v6.x, including command IDs, decoder/encoder register maps, codec IDs, alignments, and internal buffer sizing rules.
- Important symbols: host/RISC command registers and IDs, decoder/encoder parameter registers, codec constants like `S5P_FIMV_CODEC_H264_DEC_V6`, alignment constants, scratch/ME/TMV size macros, and variant limits like `MAX_FW_SIZE_V6`.
- Dependencies/integration: foundational header for v6+ code paths; `s5p_mfc_cmd_v6.c`, control logic, and ops layers depend on these offsets to talk to firmware.
- Risks/study notes: this is the core hardware ABI for most later generations; later headers override or extend pieces, so when tracing behavior always check whether v7/v8/v10/v12 redefine a register or size rule.
