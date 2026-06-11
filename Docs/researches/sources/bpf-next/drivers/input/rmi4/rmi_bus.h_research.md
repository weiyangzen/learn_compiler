# Research: sources/bpf-next/drivers/input/rmi4/rmi_bus.h

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_bus.h`
- Purpose: internal/public RMI bus API and core abstractions shared across the subsystem.
- Important symbols/config: `struct rmi_function`, `struct rmi_function_handler`, transport read/write/reset helpers (`rmi_read*`, `rmi_write*`, `rmi_reset()`), debug flags, and utility accessors for platform data and driver conversion.
- Dependencies/integration/risk: included broadly across RMI function/driver sources; variable-length `irq_mask[]` and callback-heavy handler model are important study points for understanding ownership and interrupt routing.
