# Research: sources/bpf-next/drivers/media/usb/siano/smsusb.c

Source group: `group-002268-cdcea3e6eaa5`
Grouped report: `Docs/researches/groups/group-002268-cdcea3e6eaa5_research.md`

## `sources/bpf-next/drivers/media/usb/siano/smsusb.c`
- Purpose: USB transport/firmware loader for Siano SMS1xxx receivers, handing received messages to `smscore` and optionally registering a media controller device.
- Important symbols: USB buffer sizes `USB1_BUFFER_SIZE` / `USB2_BUFFER_SIZE`, URB pool sizes `MAX_BUFFERS` / `MAX_URBS`, device state enum `SMSUSB_*`, and firmware lookup helpers (`smsusb1_fw_lkup`, `sms_get_fw_name`, `smsusb1_load_firmware`).
- Integration role: `smsusb_probe()` handles cold Stellar ROM devices by loading firmware and expecting re-enumeration; warm devices go through `smsusb_init_device()`, which discovers endpoints, configures `smsdevice_params_t`, registers with `smscore`, allocates URBs, starts streaming, and starts the core device.
- Dependencies: Siano core APIs (`smscore_register_device`, `smscore_start_device`, `smscore_getbuffer`, `smscore_onresponse`), shared board metadata from `sms-cards.h`, endianness fixups from `smsendian.h`, USB bulk messaging, and optional media-controller registration.
- Risks: suspend/resume state handling is thin; `smsusb_suspend()` sets `state = SMSUSB_SUSPENDED`, but `smsusb_resume()` restarts URBs without restoring `SMSUSB_ACTIVE`, which may block later `smsusb_sendrequest()` calls. Response handling depends on split-message alignment flags and manual header relocation, so malformed headers can corrupt buffer interpretation. Worker-based URB resubmission means shutdown paths must fully quiesce URBs and queued work.
- Study notes: `smsusb_onresponse()` is the key receive path; understand `MSG_HDR_FLAG_SPLIT_MSG` and `response_alignment` if studying firmware protocol quirks. Device family selection is board-type driven: `SMS_STELLAR` uses mode-detect/setmode handlers and smaller buffers, while later families enable `SMS_DEVICE_FAMILY2`.
