# Research: sources/bpf-next/arch/arm/mach-s3c/regs-usb-hsotg-phy-s3c64xx.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/regs-usb-hsotg-phy-s3c64xx.h`
- Purpose: S3C64XX USB HS OTG PHY register/bit definitions (`S3C_PHYPWR`, `S3C_PHYCLK`, `S3C_RSTCON`, `S3C_PHYTUNE`).
- Dependencies/integration: used by `setup-usb-phy-s3c64xx.c` to power, clock, and reset the device PHY. Risk: this is low-level PHY sequencing; wrong clock select or powerdown bits can brick OTG until reset.
