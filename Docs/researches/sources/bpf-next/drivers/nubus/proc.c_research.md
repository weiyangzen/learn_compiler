# Research: sources/bpf-next/drivers/nubus/proc.c

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/nubus/proc.c`
- **Purpose:** Procfs presentation layer for NuBus boards and ROM resources, mirroring the discovered resource tree under `/proc/bus/nubus`.
- **Important symbols/config:** `nubus_proc_add_board()`, `nubus_proc_add_rsrc_dir()`, `nubus_proc_add_rsrc_mem()`, and `nubus_proc_add_rsrc()` create directories/files. `struct nubus_proc_pde_data` stores either a ROM pointer+size or a tiny inline numeric resource.
- **Dependencies:** Depends on procfs, seq_file, NuBus resource walkers from `nubus.c`, and the global `nubus_populate_procfs` policy knob.
- **Integration role:** Optional observability/debug interface layered on top of the discovery phase. Files either dump raw ROM bytes through `nubus_seq_write_rsrc_mem()` or encode 24-bit scalar resource values directly.
- **Risks:** PDE private data allocations are not explicitly freed in this file, so lifetime depends on procfs teardown behavior. `nubus_proc_rsrc_show()` refuses to emit if `res_size > m->size`, which can truncate visibility for larger resources instead of streaming them incrementally.
- **Study notes:** This file is read-mostly infrastructure. The notable design choice is that unrecognized resources become empty files or raw bytes rather than parsed records.
