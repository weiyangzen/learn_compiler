# Research: sources/binutils-gdb/sim/ppc/hw_register.c

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/hw_register.c`
- Purpose: dummy initialization device that writes initial CPU register values from device-tree properties.
- Important symbols: `do_register_init` recursively walks properties from oldest to newest effect by recursing on `device_next_property` before applying the current property; `register_init_data_callback` seeds traversal from the first property.
- Dependencies: `device_table.h`, `psim.h`, and `psim_write_register`.
- Integration role: typically under `/openprom/init`; property names like `pc` or `0.pc` initialize all CPUs or a specific CPU.
- Risks/study notes: property ordering is semantically important; invalid register names call `error`. The recursion assumes property lists are reasonably small.
