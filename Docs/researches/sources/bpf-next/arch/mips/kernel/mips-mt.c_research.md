# Research: sources/bpf-next/arch/mips/kernel/mips-mt.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/mips-mt.c`
Purpose: generic MIPS MT runtime tuning and class registration.

Key symbols/configuration: boot params `maxvpes=`, `maxtcs=`, `rpsctl=`, `nblsu=`, `config7=`, `itcbase=`; globals `vpelimit`, `tclimit`, `itc_base`; main routine `mips_mt_set_cpuoptions()`; exported class `mt_class`.

Dependencies/integration: directly manipulates CP0 `Config7`, `ErrCtl`, D-cache tag operations, and 34K-family ITC configuration. Registers a sysfs class via `subsys_initcall`.

Risks/study notes: this file exposes low-level tuning knobs that can override hardware defaults. ITC setup is highly CPU-family-specific and writes through cache-tag side channels, so misconfiguration would be hard to debug.
