# Research: sources/bpf-next/drivers/net/usb/huawei_cdc_ncm.c

Source group: `group-002708-3770ce1aa27a`
Grouped report: `Docs/researches/groups/group-002708-3770ce1aa27a_research.md`

## `sources/bpf-next/drivers/net/usb/huawei_cdc_ncm.c`
- Purpose: Huawei-specific wrapper around the generic CDC NCM/usbnet stack for devices that speak NCM for data but also expose an encapsulated management/AT channel.
- Important symbols/configuration: `struct huawei_cdc_ncm_state` stores the NCM context, PM refcount, subdriver, and control/data interfaces. `huawei_cdc_ncm_bind()` forces altsetting `1` and sets `CDC_NCM_FLAG_NDP_TO_END` plus `CDC_NCM_FLAG_PREFER_NTB32`, reflecting Huawei framing quirks.
- Dependencies/integration: depends on `usbnet`, `cdc_ncm`, and `usb_cdc_wdm`. After `cdc_ncm_bind_common()`, it registers a WDM subdriver on the control interface using `usb_cdc_wdm_register(..., WWAN_PORT_AT, ...)`, then clears `usbnet_dev->status` so usbnet does not reuse the status endpoint.
- Power-management role: `huawei_cdc_ncm_manage_power()` maintains an atomic PM usage counter and toggles `needs_remote_wakeup`; suspend/resume chain both usbnet and the WDM subdriver so the AT channel and NCM path remain coordinated.
- Risks: `usbnet_dev->data` is cast to `struct huawei_cdc_ncm_state`, so layout assumptions matter; visible code assumes `drvstate->ctx` is already populated by common bind logic. PM helper ignores `usb_autopm_get_interface()` errors and always returns `0`, which hides failures. Suspend/resume ordering is asymmetric but intentional: on suspend usbnet goes first, then subdriver; on resume subdriver may resume first, then usbnet.
- Study notes: this file is mainly policy glue. The real transport logic lives in generic `cdc_ncm_*` and WDM code; the Huawei-specific value is in flags, WDM registration, and coordinated PM.
