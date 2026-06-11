# Research: sources/binutils-gdb/gdb/vax-bsd-nat.c

Source group: `group-000402-ecbd967ea8dc`
Grouped report: `Docs/researches/groups/group-000402-ecbd967ea8dc_research.md`

## `sources/binutils-gdb/gdb/vax-bsd-nat.c`
- Purpose: native NetBSD/OpenBSD-style VAX target support for live ptrace debugging plus kernel VM PCB register extraction.
- Main symbols: `vax_bsd_nat_target` overrides `fetch_registers`/`store_registers`; `vaxbsd_supply_gregset` and `vaxbsd_collect_gregset` translate raw `struct reg` storage to GDB regcache layout; `vaxbsd_supply_pcb` populates registers from a kernel `struct pcb`.
- Dependencies: OS headers (`sys/ptrace.h`, `machine/reg.h`, `machine/pcb.h`), generic native layers (`inf-ptrace.h`, `netbsd-nat.h`), VAX register numbering from `vax-tdep.h`, and kernel-VM support in `bsd-kvm.h`.
- Integration role: plugs a concrete native target instance into GDB via `add_inf_child_target`, and separately registers PCB decoding for kernel-image debugging with `bsd_kvm_add_target`.
- Risks: `vaxbsd_collect_gregset` iterates `i <= VAX_NUM_REGS`, unlike the supply loop’s `< VAX_NUM_REGS`; if `struct reg` only has 17 register slots this is an off-by-one write/read hazard, otherwise it reflects an ABI detail not visible here.
- Study notes: compare register ordering here with `vax-tdep.c`’s `vax_supply_gregset` and `VAX_NUM_REGS` in the header to verify whether the `<=` loop is intentional.
