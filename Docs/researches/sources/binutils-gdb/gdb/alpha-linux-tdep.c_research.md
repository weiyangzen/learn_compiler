# Research: sources/binutils-gdb/gdb/alpha-linux-tdep.c

Source group: `group-000277-a31ddcd18806`
Grouped report: `Docs/researches/groups/group-000277-a31ddcd18806_research.md`

## `sources/binutils-gdb/gdb/alpha-linux-tdep.c`
- Purpose: Alpha/Linux OSABI layer for signal trampolines, regset/core-note handling, and Alpha-specific Linux signal-number translation.
- Important symbols: `alpha_linux_sigtramp_offset[_1]` detects Linux sigreturn trampolines by exact instruction encodings; `alpha_linux_sigcontext_addr` computes `sigcontext`/`ucontext` location from trampoline flavor; `alpha_linux_{supply,collect}_{g,f}regset` define core/register-note transfer; `alpha_linux_gdb_signal_from_target` and `_to_target` map Alpha-specific signal numbering.
- Dependencies: `alpha_read_insn`, Alpha reg helpers, `linux_init_abi`, `alpha_dwarf2_init_abi`, SVR4 solib hooks, TLS hook `svr4_fetch_objfile_link_map`, generic Linux signal conversion fallbacks.
- Integration role: `alpha_linux_init_abi` fills `alpha_gdbarch_tdep` hooks (`dynamic_sigtramp_offset`, `sigcontext_addr`, `pc_in_sigtramp`, `jb_pc`, `jb_elt_size`) and registers regset iteration for core files.
- Risks: sigtramp recognition is hardcoded to a small set of instruction encodings and historical variants; future kernel trampoline changes or uncommon assembler encodings could defeat unwinding. Length checks allow missing PC/UNIQUE beyond minimum buffer size, so partial notes are tolerated but may reduce fidelity.
- Study notes: the file shows the Alpha port’s pattern of pushing OS-specific unwind knowledge into `alpha_gdbarch_tdep` rather than duplicating whole unwinders.
