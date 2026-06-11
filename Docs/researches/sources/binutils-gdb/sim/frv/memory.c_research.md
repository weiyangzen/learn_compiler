# Research: sources/binutils-gdb/sim/frv/memory.c

Source group: `group-000612-4a3475ae4c9b`
Grouped report: `Docs/researches/groups/group-000612-4a3475ae4c9b_research.md`

## `sources/binutils-gdb/sim/frv/memory.c`
Implements FR-V memory access semantics with machine-specific access checks, cache-backed reads/writes, and write-queue integration. It distinguishes instruction fetches from data accesses and specializes access policy for FR400/450, FR500/tomcat/frv, and FR550.

Important symbols are the address-check helpers (`check_data_read_address`, `check_readwrite_address`, `check_insn_read_address`, `check_write_address`) and their per-machine variants. These functions encode alignment policy, reserved/illegal address ranges, and whether a fault becomes `data_access_error`, `data_access_exception`, `mem_address_not_aligned`, `instruction_access_error`, or `instruction_access_exception`. The read/write family (`frvbf_read_mem_*`, `frvbf_write_mem_*`, `frvbf_mem_set_*`) integrates with the data cache, the profiling model (`model_insn` path records load/store metadata instead of completing accesses), and the write queue (`frv_set_write_queue_slot` tags writes with VLIW slot identity).

Dependencies include cache APIs/macros, interrupt queue helpers, endianness conversion macros (`H2T_*`, `T2H_*`), CGEN memory primitives, and machine IDs. Integration role is the simulator’s architectural memory boundary: every load/store/instruction fetch path reaches here or its wrappers. Risks include subtle FR550 cross-cache-line handling, alignment correction after queuing interrupts, and split responsibilities between enqueue-time write helpers and later `mem_set_*` execution. Study note: the read/write wrappers queue work first, while `mem_set_*` performs final checked stores; that separation matters for imprecise exceptions.
