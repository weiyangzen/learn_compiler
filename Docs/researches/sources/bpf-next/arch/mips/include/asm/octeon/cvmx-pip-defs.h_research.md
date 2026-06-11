# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pip-defs.h

Source group: `group-000780-0acb72838e68`
Grouped report: `Docs/researches/groups/group-000780-0acb72838e68_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pip-defs.h`
- Purpose: primary CSR ABI for the Packet Input Processor (PIP), spanning parse modes, per-port configuration, QoS/tagging tables, alternate skip logic, error/status interrupts, and extensive traffic statistics.
- Important symbols: `enum cvmx_pip_port_parse_mode`; `CVMX_PIP_PRT_CFGX`, `CVMX_PIP_PRT_TAGX`, `CVMX_PIP_PRT_CFGBX`, `CVMX_PIP_QOS_*`, `CVMX_PIP_TAG_*`, `CVMX_PIP_STAT*`; unions for port config/tagging, global control, watchers, stats, and special selectors like `bsel_*`.
- Dependencies/integration: depends on MMIO helpers and compile-time endianness; this is the typed register substrate consumed directly by `cvmx-pip.h` inline helpers and likely by ingress/network bring-up code.
- Risks/study notes: many unions have per-model layouts (`cn30xx` through `cn68xxp1`), so field availability changes across chips; statistics exist in multiple address families (`STAT*_PRTX`, `STAT*_X`, `XSTAT*`, `*_PKNDX`), which suggests different counting scopes that callers must not conflate.
