# Research: sources/binutils-gdb/gdb/amd64-darwin-tdep.c

Source group: `group-000277-a31ddcd18806`
Grouped report: `Docs/researches/groups/group-000277-a31ddcd18806_research.md`

## `sources/binutils-gdb/gdb/amd64-darwin-tdep.c`
- Purpose: Darwin x86-64 OSABI layer, especially signal-frame unwinding and Darwin-specific thread-state register mapping.
- Important symbols: `amd64_darwin_thread_state_reg_offset` maps Mach `x86_thread_state64` slots to GDB regnums; `amd64_darwin_sigcontext_addr` finds `mcontext` through the saved fourth signal-handler argument in `%rbx`; `x86_darwin_init_abi_64` configures ABI, sigtramp hooks, `jb_pc_offset`, and Darwin solib ops.
- Dependencies: AMD64 generic ABI init, Darwin/i386 tdep, Mach/Darwin solib support, DWARF frame hooks.
- Integration role: registers `GDB_OSABI_DARWIN` for `bfd_arch_i386`/`bfd_mach_x86_64`; populates i386/amd64 shared tdep structure fields used by common unwinding code.
- Risks: sigcontext discovery depends on exact Darwin user-context layout offsets (`48`, then `+16` to first register slot); structure drift would break unwinding.
- Study notes: although this is AMD64-specific, it reuses i386 Darwin infrastructure heavily through `i386_gdbarch_tdep`.
