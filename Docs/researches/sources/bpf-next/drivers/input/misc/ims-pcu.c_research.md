# Research: sources/bpf-next/drivers/input/misc/ims-pcu.c

Source group: `group-002022-9091d7452fe9`
Grouped report: `Docs/researches/groups/group-002022-9091d7452fe9_research.md`

## `sources/bpf-next/drivers/input/misc/ims-pcu.c`
- Purpose/flow: Large USB CDC-style driver for IMS Passenger Control Units; in application mode it creates button/gamepad input devices plus a backlight LED, and in bootloader mode it can flash firmware and relaunch the application image.
- Key symbols/config/deps/study: `struct ims_pcu` contains USB endpoints/URBs, command buffers, completions, sysfs state, and optional gamepad/backlight state; `ims_pcu_send_command()`/`ims_pcu_process_data()` implement an STX/DLE/ETX framed protocol; firmware updates use Intel HEX helpers (`request_ihex_firmware`, `ihex_next_binrec`) and bootloader commands (`PROGRAM_DEVICE`, `READ_APP`, `LAUNCH_APP`). Risk/study note: this file mixes manual USB resource management, async firmware flows, sysfs command execution, and application/bootloader disconnect-reconnect behavior, so protocol framing, command completion matching, and the address-adjustment quirk (`addr / 2`) are the critical paths to understand first.
