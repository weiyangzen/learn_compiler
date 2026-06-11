# Research: sources/binutils-gdb/sim/ft32/interp.c

Source group: `group-000616-24de944a634b`
Grouped report: `Docs/researches/groups/group-000616-24de944a634b_research.md`

## `sources/binutils-gdb/sim/ft32/interp.c`
- Purpose: full interpreter for FT32, including memory model, instruction decode/execute loop, register accessors, simulator open/create hooks, and some simulated I/O devices.
- Important symbols/config: `RAM_BIAS` maps FT32 Harvard RAM into unified sim address space; `ft32_align` enforces FT32’s silent address alignment rules; `cpu_mem_read/write` implement RAM plus special I/O addresses such as console I/O, PM write port unlock, cycle timer, debug write, and exit trap at `0x1fffc`.
- Dependencies: sim core memory APIs, BFD start address loading, FT32 opcode field definitions from `opcode/ft32.h`, FT32 shortcode decode for `bfd_mach_ft32b`, and generic event queue handling.
- Integration role: `step_once` is the central behavioral model. It fetches, optionally decompresses shortcodes, handles the breakpoint encoding (`call 8`), decodes fields, executes one of many instruction classes, updates `pc/cycles/num_i`, and cooperates with `sim_events_tick/process`. `sim_open` wires register and PC callbacks for GDB.
- Risks: many operations trust hardware-defined behavior without defensive checks. Division/modulo paths do not visibly guard all zero-divisor cases. I/O decoding is ad hoc and part of the architectural ABI for bare-metal programs. `sim_create_inferior` computes `addr` but never calls `ft32_pc_set`; it sets `SP` to the BFD start address instead, which may be intentional for FT32 runtime conventions but is worth verifying.
- Study notes: examine `FT32_PAT_*` constants in `opcode/ft32.h` alongside `step_once`; that is the real decode contract. The FFU op block also embeds libc-like helpers (`strcmp`, `memcpy`, `strlen`, `memset`, `stpcpy`, `streamout`) as single instructions.
