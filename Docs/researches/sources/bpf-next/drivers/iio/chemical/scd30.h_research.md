# Research: sources/bpf-next/drivers/iio/chemical/scd30.h

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/chemical/scd30.h`
Header for the SCD30 core/transport split. It defines the shared `struct scd30_state`, command enum, command callback signature `scd30_command_t`, measurement count, and exported `scd30_probe()` / `scd30_pm_ops`. Integration role is the state and transport abstraction boundary; since no implementation is shown here, the main study note is that both IRQ- and command-transport concerns are intentionally centralized in the state struct.
