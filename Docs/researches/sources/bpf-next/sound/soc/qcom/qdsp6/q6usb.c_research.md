# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6usb.c

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6usb.c`
- Purpose: Qualcomm USB backend DAI for DSP USB audio offload, plus glue to the `snd_soc_usb` framework and a QC auxiliary device.
- Key symbols: `struct q6usb_port_data` holds `snd_soc_usb`, jack pointer, DSP offload private data, and a list of discovered USB devices; `q6usb_hw_params()` validates the active USB device format then sends device parameters to AFE with `afe_port_send_usb_dev_param()`.
- Integration: registers one BE DAI `USB_RX_BE` with id `USB_RX`; component match is `"qcom,q6usb"`; component probe creates aux device `"qc-usb-audio-offload"` and a `snd_soc_usb` port with callbacks for connection status and route updates.
- Dependencies: AFE USB config, ASoC USB helpers, DAPM traversal to find active `MultiMedia* -> USB Mixer` route, IOMMU SID parsing from DT property `iommus`, interrupt index property `qcom,usb-audio-intr-idx`.
- Risks / study notes: only playback offload is handled; latest-connected USB device wins via `list_last_entry`; `snd_soc_usb_allocate_port()` failure is collapsed to `-ENOMEM` even for other PTR_ERR causes; route detection depends on widget naming conventions.
