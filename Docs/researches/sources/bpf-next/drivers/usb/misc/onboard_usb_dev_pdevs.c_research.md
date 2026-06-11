# Research: sources/bpf-next/drivers/usb/misc/onboard_usb_dev_pdevs.c

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/onboard_usb_dev_pdevs.c`
- Purpose: exported helper API for creating and destroying platform devices representing onboard USB devices discovered beneath a parent hub.
- Important symbols/config: `struct pdev_list_entry`, `onboard_dev_create_pdevs()`, `onboard_dev_destroy_pdevs()`, and helper `of_is_onboard_usb_dev()`.
- Dependencies: device tree child-node discovery via `usb_of_get_device_node()`, platform-device creation/destruction, HCD primary/secondary hub distinctions, and the `onboard_dev_match` table from the header.
- Integration role: lets hub-side code create one platform device per supported onboard child, while avoiding duplicates for shared DT nodes, secondary root hubs, and peer-hub topologies.
- Risks: correctness depends on DT topology, especially `peer-hub` links; failure after platform-device creation but before list insertion destroys the platform device immediately, so list ownership is the only lifetime tracking in this file.
- Study notes: the long comment block explains why root-hub and peer-hub cases are special; this file is infrastructure glue, not a device driver by itself.
