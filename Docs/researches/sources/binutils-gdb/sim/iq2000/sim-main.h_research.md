# Research: sources/binutils-gdb/sim/iq2000/sim-main.h

Source group: `group-000619-fd996f31d0fb`
Grouped report: `Docs/researches/groups/group-000619-fd996f31d0fb_research.md`

## `sources/binutils-gdb/sim/iq2000/sim-main.h`
Purpose: central IQ2000 simulator header defining CPU-private storage, memory mapping helpers, and core simulator hooks.

Important symbols/configuration: `WITH_SCACHE_PBB 1` enables the scache/per-basic-block execution style globally for this family; `struct iq2000_sim_cpu` conditionally embeds `IQ2000BF_CPU_DATA` under `WANT_CPU_IQ2000BF`; address translation macros `CPU2DATA`, `DATA2CPU`, `CPU2INSN`, `INSN2CPU`; memory sizes `IQ2000_INSN_MEM_SIZE` and `IQ2000_DATA_MEM_SIZE`; declarations for `get_h_pc`, `set_h_pc`, `do_syscall`, `do_break`.

Dependencies: sim core headers, CGEN sim support, IQ2000 opcode/descriptor headers, and ELF memory-layout constants from `elf/iq2000.h`.

Integration role: shared contract between the generated IQ2000 CGEN code and handwritten simulator glue.

Risks: the comment explicitly warns that conditional CPU-struct layout based on `WANT_CPU_*` is a bug source; address translation assumes a split instruction/data space and masks instruction addresses with `~IQ2000_INSN_MASK`, which is subtle and easy to misuse.

Study notes: `SIM_CORE_SIGNAL` is redirected to `iq2000_core_signal`, so memory/address faults are architecture-specific. This header is where the simulator’s memory topology is concretely defined.
