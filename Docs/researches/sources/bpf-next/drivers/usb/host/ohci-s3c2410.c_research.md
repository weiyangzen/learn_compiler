# Research: sources/bpf-next/drivers/usb/host/ohci-s3c2410.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-s3c2410.c`
- Samsung S3C2410 glue adding board-controlled port power and over-current reporting on top of generic OHCI behavior.
- Important symbols/config: platform callbacks via `struct s3c2410_hcd_info`, `s3c2410_start_hc()/stop_hc()`, custom `ohci_s3c2410_hub_status_data()` and `ohci_s3c2410_hub_control()`, `s3c2410_hcd_oc()`, and PM hooks.
- Dependencies/integration: uses two clocks, platform power/OC callbacks, and modifies the generic `hc_driver` after `ohci_init_driver()` to override hub methods. Risks/study notes: global `clk`/`usb_clk` storage is awkward, over-current state is partly software-synthesized rather than controller-derived, and the hub descriptor/status are intentionally postprocessed.
