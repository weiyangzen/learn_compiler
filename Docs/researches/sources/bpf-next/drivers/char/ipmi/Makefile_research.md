# Research: sources/bpf-next/drivers/char/ipmi/Makefile

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/ipmi/Makefile`
Object selection and composition for the IPMI drivers, including multi-object aggregation for `ipmi_si.o` and per-config object inclusion for host transports, BMC interfaces, and helper modules. Important wiring includes conditional fragments like `ipmi_si-$(CONFIG_HAS_IOPORT)` and `ipmi_si-$(CONFIG_PCI)`, plus the one-object-per-config mapping for files such as `bt-bmc.o`, `ipmb_dev_int.o`, and `ssif_bmc.o`. Study note: this file is the concrete build graph corresponding to `Kconfig`.
