# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_non_tensor_end_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_non_tensor_end_regs.h`
Purpose: tail section of a non-tensor MME descriptor, holding execution-control and metadata fields.  
Important symbols/configuration: registers for convolution kernel size and address, loop counts, iteration counts, `FP8_BIAS`, `RATE_LIMITER`, perf events, `PCU`, slave sync object addresses, spare master/slave words, and `WKL_ID`.  
Dependencies/integration/risk/study notes: integrates with command submission, synchronization, perf tracing, and possibly power/rate-control flows. Highest risk here is semantic misuse: many names imply cross-subsystem behavior, but this header provides only addresses, not field encodings.
