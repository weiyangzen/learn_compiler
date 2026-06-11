# Research: sources/bpf-next/drivers/mcb/mcb-lpc.c

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/mcb/mcb-lpc.c`
- LPC/non-PCI carrier for MCB devices. It creates a synthetic platform device based on DMI matches, maps a fixed FPGA window, parses the Chameleon table, and then publishes discovered child devices on the MCB bus.
- Key symbols: `mcb_lpc_create_platform_device()` seeds resources from DMI `driver_data`; `mcb_lpc_probe()` requests/maps memory, calls `chameleon_parse_cells()`, and then calls `mcb_bus_add_devices()`. Supported boards are hard-coded as `SC24` and `SC31`.
- Risks/study notes: the driver remaps only when the parsed table is smaller than `CHAM_HEADER_SIZE`; if the real table were larger than the initial header-sized map, the current flow would already have parsed beyond the mapped window; platform-device creation is global (`mcb_lpc_pdev`), so multi-instance scaling is not a goal here.
