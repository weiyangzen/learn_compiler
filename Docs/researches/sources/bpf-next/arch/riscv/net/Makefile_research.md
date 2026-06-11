# Research: sources/bpf-next/arch/riscv/net/Makefile

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/riscv/net/Makefile`
- Purpose: build selection for the RISC-V BPF JIT.
- Important symbols/config: always builds `bpf_jit_core.o` when `CONFIG_BPF_JIT`; selects `bpf_jit_comp64.o` for `CONFIG_ARCH_RV64I=y`, else `bpf_jit_comp32.o`.
- Dependencies: tied directly to Kconfig-selected ISA width and BPF JIT enablement.
- Integration/risk/study notes: this is the architecture split point between RV32 and RV64 back ends; width mismatches here would be fatal because the source files emit different ABIs and instruction sets.
