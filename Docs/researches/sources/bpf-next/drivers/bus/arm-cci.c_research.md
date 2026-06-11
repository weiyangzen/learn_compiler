# Research: sources/bpf-next/drivers/bus/arm-cci.c

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bus/arm-cci.c`
- Purpose: ARM Cache Coherent Interconnect support, including discovery, optional CCI-400 port control, and platform population for PMU children.
- Important symbols/config: global `cci_ctrl_base/phys`; `cci_probe()` plus `cci_probed()` lazy init; under `CONFIG_ARM_CCI400_PORT_CTRL`, port descriptors, CPU-to-port mapping, `cci_disable_port_by_cpu()`, `__cci_control_port_by_*()`, and the assembly `cci_enable_port_for_self()`.
- Dependencies/integration: depends on DT matching, platform device population, low-level ARM cache/SMP code, and optionally exports port-control helpers to platform power-management code.
- Risks/study notes: the port-control path is extremely low-level and intentionally avoids normal locking assumptions; the naked assembly path is ABI-sensitive and worth studying with the surrounding data-layout assumptions (`offsetof`, validity-bit encoding).
