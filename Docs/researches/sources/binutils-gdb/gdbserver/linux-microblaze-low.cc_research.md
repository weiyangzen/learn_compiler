# Research: sources/binutils-gdb/gdbserver/linux-microblaze-low.cc

Source group: `group-000407-f7d6c21a641c`
Grouped report: `Docs/researches/groups/group-000407-f7d6c21a641c_research.md`

## `sources/binutils-gdb/gdbserver/linux-microblaze-low.cc`
- Purpose: MicroBlaze-specific Linux backend providing register mapping, PC access, breakpoint encoding, and optional regset integration for the generic Linux `gdbserver` core.
- Important symbols/configuration: `microblaze_target`, `microblaze_regmap`, `microblaze_regs_info`, optional `microblaze_regsets`, and generated target description symbols `init_registers_microblaze_linux` / `tdesc_microblaze_linux`.
- Breakpoint behavior: uses a 4-byte software breakpoint instruction `0xba0c0018` (`brki r16, 0x18`). `sw_breakpoint_from_kind` returns the raw bytes of that constant; `low_breakpoint_at` reads 4 bytes and compares against the same instruction word.
- Register handling: PC is the `"rpc"` register, not `"pc"`. Register 0 is explicitly non-storable even if mapped; `low_cannot_fetch_register` allows all reads. Optional regset support uses `PTRACE_GETREGS`/`SETREGS` with `NT_PRSTATUS`.
- Endianness detail: `microblaze_collect_ptrace_register` pads sub-word registers differently on little- vs big-endian builds before writing into ptrace-sized slots. That is the most ABI-sensitive logic in this file.
- Dependencies: generic Linux low layer, ELF constants, ptrace headers, procfs, proc-service, and generated target-description sources.
- Integration role: like the m68k file, this is the arch adapter layer. It gives the generic Linux backend enough information to read/write registers, identify breakpoints, and install the right target description.
- Risks: register-map correctness and endianness handling are the main hazards. The breakpoint comparison is raw-word based, so host/inferior byte-order assumptions matter. `low_cannot_store_register` indexes `microblaze_regmap[regno]` directly, so callers must already respect valid register numbers.
- Study notes: focus on the PC register naming difference (`rpc`), the non-writable register zero rule, and the endian-aware ptrace packing. Those are the main behavior differences from simpler 32-bit backends.
