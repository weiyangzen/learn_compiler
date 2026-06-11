# Research: sources/bpf-next/drivers/media/common/siano/smscoreapi.c

Source group: `group-002102-1a89837a35bf`
Grouped report: `Docs/researches/groups/group-002102-1a89837a35bf_research.md`

## `sources/bpf-next/drivers/media/common/siano/smscoreapi.c`
- Core Siano transport/orchestration layer: owns global device/hotplug registries, client routing, DMA/common-buffer pools, firmware loading, mode switching, GPIO helpers, IR bring-up, and the response dispatcher; it depends on `smscoreapi.h` message/ABI definitions plus board data from `sms-cards.h` and IR support from `smsir.h`.
- Important symbols are `smscore_register_device()`, `smscore_start_device()`, `smscore_set_device_mode()`, `smscore_onresponse()`, the `smscore_fw_lkup` table, and the `siano_msgs[]` decoder; notable risks are unsynchronized registry field updates, `smscore_notify_clients()` relying on remove handlers to unregister themselves, `smscore_putbuffer()` waking waiters before enqueueing the buffer, duplicate `MSG_SMS_INIT_DEVICE_REQ` sending in `smscore_set_device_mode()`, the documented `gpio_get_res` race, and the likely mistaken export line after `smscore_led_state()` exporting `smscore_set_board_id` again.
