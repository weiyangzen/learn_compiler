# Research: sources/bpf-next/drivers/input/rmi4/rmi_f34.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_f34.c`
- Purpose: RMI Function 34 firmware update core, covering legacy v5 flow directly and delegating v7+ specifics to `rmi_f34v7.c`.
- Important symbols: `rmi_f34_command()` issues bootloader commands and waits for completion; `rmi_f34_write_blocks()` programs firmware/config block-by-block; `rmi_firmware_update()` orchestrates entering flash mode, reprobe, flashing, and reprobe back to runtime; sysfs attrs `bootloader_id`, `configuration_id`, `update_fw`, `update_fw_status`.
- Dependencies: firmware loader, RMI function/IRQ reprobe infrastructure, completion/mutex primitives, F34 metadata in `rmi_f34.h`.
- Integration role: user-facing firmware flashing entry point for the whole RMI device via sysfs on the parent `rmi_device`.
- Risks: firmware flashing tears down and rebuilds function lists mid-update, so failures can strand the device in bootloader mode; v5 image validation is strict but only covers sizes/mandatory config presence; sysfs flashing is privileged and destructive by nature.
- Study notes: separate the concerns into three layers: command transport, sysfs control plane, and update orchestration across RMI reprobe cycles.
