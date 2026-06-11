# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-npi.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-npi.c`
- Purpose: probe/enable support for NPI packet interfaces.
- Important symbols: `__cvmx_helper_npi_probe()` returns 4 ports only on certain models/passes and only when `CVMX_PKO_QUEUES_PER_PORT_PCI > 0`; `__cvmx_helper_npi_enable()` disables frame length error checks on non-CN3XXX/CN58XX models.
- Dependencies/integration: used by generic interface helpers when mode is NPI.
- Risks/study notes: packet-engine existence is pass-sensitive; enable path assumes the remote host controls actual traffic enablement.
