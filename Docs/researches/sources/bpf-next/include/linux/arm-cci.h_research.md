# Research: sources/bpf-next/include/linux/arm-cci.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/arm-cci.h`
- Purpose: public interface for ARM CCI coherent interconnect probing and port control.
- Important symbols: `cci_probed()`, port helpers `cci_ace_get_port()`, `cci_disable_port_by_cpu()`, `__cci_control_port_by_device/index()`, plus convenience enable/disable macros and `cci_enable_port_for_self()`.
- Dependencies/integration: depends on `asm/arm-cci.h`, DT `device_node`, and config gates `CONFIG_ARM_CCI` / `CONFIG_ARM_CCI400_PORT_CTRL`.
- Risks/study notes: unsupported builds return `-ENODEV` or `false`, so call sites must distinguish missing infrastructure from real runtime failures.
