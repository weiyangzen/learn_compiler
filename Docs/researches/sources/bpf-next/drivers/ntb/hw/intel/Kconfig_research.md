# Research: sources/bpf-next/drivers/ntb/hw/intel/Kconfig

Source group: `group-002928-d56f44fbeb7c`
Grouped report: `Docs/researches/groups/group-002928-d56f44fbeb7c_research.md`

## `sources/bpf-next/drivers/ntb/hw/intel/Kconfig`
Build-time configuration entry for the Intel NTB driver.

- Defines `CONFIG_NTB_INTEL` as a tristate.
- Restricts availability to `X86_64`, reflecting Intel server/SoC hardware support expectations in this driver family.
- Integration role: gates compilation of `ntb_hw_intel.o` and its generation-specific subobjects through the directory `Makefile`.
- Risk/study note: no extra dependencies are declared here beyond architecture, so runtime/probe-time device filtering is handled entirely in the driver code.
