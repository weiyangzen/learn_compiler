# Research: sources/binutils-gdb/gdb/amd64-obsd-nat.c

Source group: `group-000278-125ffdc19d02`
Grouped report: `Docs/researches/groups/group-000278-125ffdc19d02_research.md`

## `sources/binutils-gdb/gdb/amd64-obsd-nat.c`
Purpose: OpenBSD/amd64 native backend bootstrap plus kernel-VM PCB recovery support.

Important symbols/configuration:
- `amd64obsd32_r_reg_offset` maps OpenBSD amd64 host register layout to GDB i386 register numbering for compat inferiors.
- `amd64obsd_supply_pcb` reconstructs a thread’s saved registers from `struct pcb` and `struct switchframe`, distinguishing `cpu_switch()` frames from `savectx()` core-dump state.
- `the_amd64_obsd_nat_target` is the OpenBSD inferior target instance.

Dependencies/integration:
- Initializes shared native gregset globals, installs the target, and registers PCB-based kernel debugging via `bsd_kvm_add_target`.

Risks:
- PCB reconstruction depends on exact kernel stack-frame layout and only partially recovers registers in the `savectx()` case.
- Assumes readable kernel memory and valid `pcb_rsp`/`pcb_rbp`.

Study notes:
- The PCB path is the notable nonstandard part; it is for kernel virtual memory images, not ordinary user processes.
