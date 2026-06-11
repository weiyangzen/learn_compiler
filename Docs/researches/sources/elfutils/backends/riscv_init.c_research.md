# Research: sources/elfutils/backends/riscv_init.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/riscv_init.c`
Purpose: initializes the RISC-V backend and selects ABI-specific return-value logic for RV64 based on ELF flags. Important symbols: `riscv_init`, hook registrations, `eh->frame_nregs = 66`, RV64 core-note override, and dispatch to `riscv_return_value_location_lp64d/lp64f/lp64` depending on `EF_RISCV_FLOAT_ABI`. Integration role: central RISC-V backend policy point tying together relocation, disassembly, notes, machine flags, and calling convention variants; risk is direct access to `elf->state.elf64.ehdr->e_flags`, which assumes a fully initialized internal `Elf` layout.
