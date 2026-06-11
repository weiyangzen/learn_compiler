# Research: sources/bpf-next/drivers/edac/i7core_edac.c

Source group: `group-001281-e17e2251de90`
Grouped report: `Docs/researches/groups/group-001281-e17e2251de90_research.md`

## `sources/bpf-next/drivers/edac/i7core_edac.c`
- Purpose: large Nehalem/Lynnfield/Westmere EDAC driver covering DIMM discovery, MCE-based error decode, corrected-error counters, scrub-rate control, and sysfs error injection.
- Key symbols: `struct i7core_dev` groups all PCI functions per socket; `struct i7core_pvt` stores MCR/channel devices, CE counters, injection state, scrub support; PCI descriptor tables (`pci_dev_descr_*`) encode supported non-core/channel functions; `get_dimm_config()`, `i7core_check_error()`, `set_sdram_scrub_rate()` are central paths.
- Dependencies/integration: relies on PCI, DMI, MCE notifier chain, EDAC MC layers, per-socket global list/mutex, and custom sysfs device groups (`inject_addrmatch`, `all_channel_counts`); probe is indirect through X58/QPI-visible devices and then enumerates the full socket set.
- Risks/study notes: single global `probed` means one-shot controller discovery; error injection is powerful and hardware-specific, with some undocumented programming (`MC_CFG_CONTROL = 8`); the bank mask in `i7core_inject_enable_store()` (`0x15LL`) looks suspiciously narrow for a 32-bank field; RDIMM and UDIMM CE accounting use different hardware paths, while fatal/UE location comes from MCE bank 8 decoding.
