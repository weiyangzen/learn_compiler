# Research: sources/bpf-next/drivers/usb/gadget/legacy/ncm.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/ncm.c`
- Purpose: standalone gadget wrapper for the `ncm` USB Ethernet function.
- Important symbols/config: `device_desc` publishes CDC class defaults; `strings_dev` are dynamic; `ncm_config_driver` is a single self-powered configuration.
- Dependencies/integration: uses `u_ether` and `u_ncm`; `gncm_bind()` gets the `ncm` function instance, configures MAC/qmult through `f_ncm_opts`, assigns string IDs, optionally builds OTG descriptors, and adds the configuration.
- Risks: single global `f_ncm_inst`/`f_ncm`; limited logic here means correctness depends on function-layer behavior; only minimal cleanup is present, so bind error paths are worth verifying if extended.
- Study notes: key path is `gncm_bind()` plus `ncm_do_config()`; compare with `multi.c` to see the simpler single-function case.
