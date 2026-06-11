# Research: sources/binutils-gdb/gdbserver/linux-csky-low.cc

Source group: `group-000406-3b6524db9c52`
Grouped report: `Docs/researches/groups/group-000406-3b6524db9c52_research.md`

## `sources/binutils-gdb/gdbserver/linux-csky-low.cc`
- Purpose: CSKY/Linux `gdbserver` low-level target implementation, mainly for register transfer, PC access, software breakpoints, and target-description setup.
- Important symbols/configuration: `csky_target`; large `csky_regmap` for ptrace/user register offsets; software breakpoint opcodes `0x1464` and `0x14641464`; regset marshaling helpers for `struct pt_regs` and `struct user_fp`; regsets use `NT_PRSTATUS` and `NT_FPREGSET`.
- Dependencies: `linux-low.h`, `tdesc.h`, `gdb_proc_service.h`, `<asm/ptrace.h>`, `<elf.h>`, and `arch/csky.h`. TLS lookup relies on `PTRACE_GETREGSET` and `regset.tls`.
- Integration role: provides the CSKY-specific glue for register I/O and tdesc initialization. It populates both vector (`vr*`) and floating (`fr*`) registers from the same `user_fp` payload, reflecting kernel ABI packing.
- Risks: only software breakpoints are advertised (`supports_z_point_type` accepts `Z_PACKET_SW_BP` only), while hardware single-step is reported as supported with no extra logic shown here. `low_cannot_fetch/store_register` index directly into `csky_regmap` with no visible bounds check. The file header comment incorrectly says “MIPS specific,” which is a maintenance hazard.
- Study notes: read `csky_fill_pt_gregset`/`csky_store_pt_gregset` first to understand the ABI mapping, then `low_arch_setup` and `sw_breakpoint_from_kind` for debugger-visible behavior.
