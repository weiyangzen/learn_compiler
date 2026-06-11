# Research: sources/bpf-next/drivers/usb/gadget/function/f_tcm.c

Source group: `group-003417-e2c63fcad193`
Grouped report: `Docs/researches/groups/group-003417-e2c63fcad193_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_tcm.c`
- Purpose: implements a target-backed USB mass-storage gadget that can speak either Bulk-Only Transport (BOT/BBB) or USB Attached SCSI (UAS), with configfs/target-core integration.
- The file spans four concerns: BOT transport, UASP transport, target-fabric operations, and gadget-function plumbing. `TPG_INSTANCES` is fixed to `1`, so only one function instance can be associated with a target portal group at a time.
- BOT path: `bot_prepare_reqs()` allocates the CBW/data/CSW requests and primes command reception; `bot_cmd_complete()` parses CBWs through `bot_submit_command()`; `bot_send_read_response()`, `bot_send_write_request()`, and `bot_send_status()` implement data/status phases; `usbg_bot_setup()` handles `GET_MAX_LUN` and `BULK_RESET`.
- UASP path: per-stream resources are allocated by `uasp_prepare_reqs()`, command IUs are consumed by `uasp_cmd_complete()` / `usbg_submit_command()`, and responses flow through `uasp_send_read_response()`, `uasp_send_write_request()`, `uasp_send_status_response()`, and `uasp_send_tm_response()`. Active tags are tracked in `fu->stream_hash` to detect overlapped commands.
- Shared command execution bridges into target core: `get_cmd_dir()` maps SCSI opcodes to DMA direction, `usbg_submit_cmd()` / `usbg_submit_tmr()` submit work to LIO, and the `usbg_ops` `target_core_fabric_ops` table wires USB transport callbacks into target-core session/lun/command handling.
- Configfs/fabric side: WWN and TPG creation/destruction are implemented by `usbg_make_tport()`, `usbg_make_tpg()`, `usbg_drop_tpg()`, and `tcm_usbg_make_nexus()` / `tcm_usbg_drop_nexus()`. The visible configfs attribute is `nexus`, which creates/drops the initiator nexus.
- Gadget side: one interface exposes altsetting `USB_G_ALT_INT_BBB` for BOT and `USB_G_ALT_INT_UAS` for UASP, with FS/HS/SS descriptor sets. `tcm_set_alt()` defers reconfiguration through a work item and returns `USB_GADGET_DELAYED_STATUS`; `tcm_delayed_set_alt()` tears down the old transport, brings up the new one, and calls `usb_composite_setup_continue()`.
- Risks/study notes: transport state machines are highly asynchronous and manually manage request/data-buffer lifetime; overlap detection in UASP is timing-sensitive and includes a 1 ms wait to reduce false positives; BOT can wedge the IN endpoint on bad CBWs; several comments explicitly assume per-command stage sequencing and would need re-evaluation if concurrency changes.
