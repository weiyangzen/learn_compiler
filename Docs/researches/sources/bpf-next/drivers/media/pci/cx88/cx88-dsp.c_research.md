# Research: sources/bpf-next/drivers/media/pci/cx88/cx88-dsp.c

Source group: `group-002162-0f0fb74e9c77`
Grouped report: `Docs/researches/groups/group-002162-0f0fb74e9c77_research.md`

## `sources/bpf-next/drivers/media/pci/cx88/cx88-dsp.c`
- Purpose: software stereo/SAP detection for analog audio using samples from the audio/RDS FIFO.
- Important symbols: fixed-point trig/Goertzel helpers `int_cos`, `int_goertzel`; magnitude helpers `freq_magnitude`, `noise_magnitude`; detectors `detect_a2_a2m_eiaj`, `detect_btsc`; FIFO reader `read_rds_samples`; exported decision function `cx88_dsp_detect_stereo_sap`.
- Dependencies: shared core state (`core->tvaudio`, `core->last_change`), audio DMA/RDS FIFO SRAM channel `SRAM_CH27`, audio control registers, jiffies timing, and integer math helpers.
- Integration role: optional analysis logic layered on top of the shared audio path; it does not drive DMA itself, it consumes samples if audio/RDS capture is already enabled.
- Risks: BTSC detection is effectively unfinished and returns `UNSET`; several frequency constants are explicitly marked as probably needing adjustment; detection is gated on assumed FIFO sample rates and a fixed 500 ms settling delay after audio standard changes.
- Study notes: this file is self-contained DSP logic. If stereo autodetection is wrong, the first things to verify are the baseband frequency constants and whether CH27 sample timing matches the assumptions in the comments.
