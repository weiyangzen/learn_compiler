# Research: sources/bpf-next/drivers/usb/gadget/legacy/cdc2.c

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/cdc2.c`
- Purpose: legacy composite gadget that always exposes CDC ECM plus CDC ACM in one configuration.
- Important symbols: `cdc_bind()`, `cdc_do_config()`, `cdc_unbind()`; device ID constants and dynamic OTG/string setup.
- Dependencies/integration: obtains `"ecm"` and `"acm"` function instances; uses `USB_ETHERNET_MODULE_PARAMETERS()` to configure host/device MACs and `qmult` through `f_ecm_opts`.
- Risks: only works when `can_support_ecm()` succeeds; partial function-add cleanup is hand-coded and order-sensitive.
- Study notes: unlike `ether.c`, this file does not fall back to CDC subset or EEM; it is a fixed two-function composition.
