# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-sdr-cap.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-sdr-cap.c`
Implements SDR capture queue ops, thread scheduling, tuner/frequency ioctls, format negotiation, and IQ sample synthesis. The worker thread paces buffers from `sdr_adc_freq` and `SDR_CAP_SAMPLES_PER_BUF`; `vivid_sdr_cap_process()` generates an FM-modulated 1 kHz tone using fixed-point trig and `dev->sdr_fm_deviation`, outputting either unsigned or signed 8-bit complex samples (`V4L2_SDR_FMT_CU8` / `CS8`). Dependencies include VB2, kthreads, fixed-point math helpers, and the SDR deviation control defined in `vivid-ctrls.c`. Study notes: queue allocation always uses the maximum one-plane size while active `buffersize` is negotiated separately, and ADC frequency changes during streaming rely on `sdr_cap_seq_resync`.
