# Research: sources/bpf-next/drivers/char/ipmi/ipmi_dmi.h

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_dmi.h`
Small header that conditionally exposes `ipmi_dmi_get_slave_addr()` to other IPMI code and pulls in `ipmi_si.h` for `enum si_type`. Its integration role is purely cross-file linkage between DMI discovery and later interface initialization. Study note: the `#ifdef CONFIG_IPMI_DMI_DECODE` guard means callers must compile-condition their use accordingly.
