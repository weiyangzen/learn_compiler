# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_awg_utils.c

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_awg_utils.c`
Purpose: generate AWG microcode for data-enable timing mode. Important symbols are opcode encodings, `awg_generate_instr()`, `awg_generate_line_signal()`, and `sti_awg_generate_code_data_enable_mode()`, which expand timing parameters into a caller-provided instruction RAM buffer; dependencies are just DRM logging and `sti_awg_utils.h`, and the integration role is firmware-style instruction synthesis for another STI display block. Risks/study notes: instruction RAM is capped at 64 entries, only DE-mode generation is present here, and large timings rely on correct instruction splitting to stay within that cap.
