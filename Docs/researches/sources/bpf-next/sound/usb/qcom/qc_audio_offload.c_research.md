# Research: sources/bpf-next/sound/usb/qcom/qc_audio_offload.c

Source group: `group-004409-0edafe7e88b1`
Grouped report: `Docs/researches/groups/group-004409-0edafe7e88b1_research.md`

## `sources/bpf-next/sound/usb/qcom/qc_audio_offload.c`
- Purpose: Qualcomm-specific USB audio offload bridge that hands USB stream resources to an external DSP via QMI and xHCI sideband interfaces.
- Key pieces: global device/service state (`uadev[]`, `uaudio_qdev`, `uaudio_svc`), IOVA management (`uaudio_get_iova` / `uaudio_put_iova`, map/unmap helpers), QMI request handling (`handle_uaudio_stream_req`), stream bring-up/teardown (`enable_audio_stream`, `disable_audio_stream`, `prepare_qmi_response`), xHCI sideband event handling, and auxiliary-driver probe/remove hooks that register `snd_usb_platform_ops`.
- Dependencies/integration: pulls together ALSA USB core (`snd_usb_hw_params/free`, platform connect/disconnect hooks), ASoC USB backend (`snd_soc_usb_*`), Qualcomm QMI, xHCI sideband resource export, IOMMU mapping, and the QMI wire schema from `usb_audio_qmi_v01.h`.
- Risks/study notes: this is global-state-heavy and cleanup-sensitive. Visible issues include an ignored return from `qc_usb_audio_offload_init_qmi_dev()`, `qc_usb_audio_offload_fill_avail_pcms()` always returning `-1`, and `enable_audio_stream()` accepting `datainterval` without using it in the shown code, so QMI `service_interval` appears parsed but not applied here. Also study type/error paths closely: resource mapping, kref-based lifetime, and disconnect/suspend coordination are the failure-prone parts.
