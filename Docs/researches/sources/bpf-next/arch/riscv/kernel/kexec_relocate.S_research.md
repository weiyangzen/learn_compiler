# Research: sources/bpf-next/arch/riscv/kernel/kexec_relocate.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/kexec_relocate.S`
- Purpose: relocation trampoline for kexec and a simpler no-relocate path for crash kernels.
- Important symbols: `riscv_kexec_relocate`, `riscv_kexec_norelocate`, `riscv_kexec_relocate_size`.
- Dependencies: kexec indirection entry encoding bits, physical-address execution after SATP disable, `fence.i`.
- Integration role: copied into control memory and executed during `machine_kexec()` to copy pages and jump to the new kernel.
- Risks: hand-parses relocation entry tags in low bits and relies on physical execution after SATP changes; any mismatch with generic kimage entry encoding is fatal.
- Study notes: `riscv_kexec_relocate` sets `stvec` to the physical address of its main loop before disabling paging so control flow remains valid.
