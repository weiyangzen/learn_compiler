# Research: sources/bpf-next/sound/soc/intel/atom/sst/sst_drv_interface.c

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst/sst_drv_interface.c`
- Purpose: Adapter layer exposing SST core operations as `sst_ops` and `compress_sst_ops` used by the ALSA platform driver.
- Important symbols: `sst_power_control()`, PCM/compress open/close/start/pause/resume/timestamp helpers, `sst_send_byte_stream()`, static ops tables `pcm_ops` and `compr_ops`, and registration bridge `sst_register()` / `sst_unregister()`.
- Dependencies: Calls into core helpers such as `sst_get_stream()`, `sst_prepare_and_post_msg()`, `sst_pause_stream()`, `sst_send_byte_stream_mrfld()`, and PM runtime. Depends on mailbox timestamp layout from `sst-mfld-dsp.h`.
- Integration role: Converts generic ALSA/runtime concepts into the internal SST core API expected by `sst-mfld-platform*.c`. This is where `struct sst_device` gets populated and registered globally.
- Risks: Several functions treat firmware-not-running as no-op success (`sst_stream_start/drop/pause/resume/init`), which hides failures during reset/recovery windows; `sst_cdev_ack()` writes `bytes_copied` directly into mailbox state; compress codec caps are hardcoded and minimal.
- Study notes: This file is the narrow waist of the legacy stack. If the platform driver calls `sst->ops`, it lands here first before entering the deeper IPC/stream logic.
