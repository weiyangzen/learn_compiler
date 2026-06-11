# Research: sources/bpf-next/include/linux/platform_data/usb-ohci-s3c2410.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/usb-ohci-s3c2410.h`
Purpose: Samsung OHCI host-port platform data. Key symbols: `S3C_HCDFLG_USED`, `struct s3c2410_hcd_port`, `struct s3c2410_hcd_info`, helper `s3c2410_usb_report_oc()`, and `s3c_ohci_set_platdata()`. Integration role is conveying per-port power and overcurrent handling callbacks to the OHCI glue. Risks/study: `report_oc` is optional and wrapped safely; per-port state fields are mutable runtime state, not just config.
