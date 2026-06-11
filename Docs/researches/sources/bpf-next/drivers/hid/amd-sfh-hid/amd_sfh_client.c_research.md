# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/amd_sfh_client.c

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/amd_sfh_client.c`
Client layer that manages discovered sensors as HID devices, request queuing, polling work, and suspend/resume policy. Key symbols are `amd_sfh_get_report()`, `amd_sfh_set_report()`, `amd_sfh_work()`, `amd_sfh_work_buffer()`, `amd_sfh_hid_client_init()`, and `amd_sfh_hid_client_deinit()`; it allocates DMA buffers, report descriptors, feature/input buffers, starts/stops sensors through `mp2_ops`, and registers each enabled sensor via `amdtp_hid_probe()`. Dependencies include `amd_sfh_hid.h`, `amd_sfh_pcie.h`, descriptor ops injected into `amd_mp2_ops`, delayed work, list management, and HID core callbacks. Risks/study points: `amd_sfh_work()` assumes `req_list->list` is non-empty when scheduled, polling is perpetual via `AMD_SFH_IDLE_LOOP`, and cleanup mixes `devm_kfree()` with `amd_sfh_hid_client_deinit()`, so lifecycle reasoning matters.
