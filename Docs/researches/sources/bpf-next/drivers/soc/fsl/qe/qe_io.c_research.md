# Research: sources/bpf-next/drivers/soc/fsl/qe/qe_io.c

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qe/qe_io.c`
- Low-level QE parallel I/O configuration layer: maps the parallel I/O block, configures per-pin direction/assignment/open-drain state, writes output data, and applies device-tree `pio-map` tables.
- Important symbols are `par_io_init()`, `__par_io_config_pin()`, `par_io_config_pin()`, `par_io_data_set()`, and `par_io_of_config()`. The core helper writes `cpodr`, `cpdir*`, and `cppar*` bitfields directly based on port/pin numbering.
- Depends on QE PIO register definitions and OF resource/property APIs. Integration role is shared support for QE GPIO and other QE clients that need fixed-function PIO setup.
- Risks/study notes: `has_irq` is accepted throughout but unused in the visible implementation. The mapping logic is bit-arithmetic heavy and split across first/second halves of each port, so off-by-one mistakes would be hard to diagnose.
