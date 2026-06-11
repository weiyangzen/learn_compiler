# Research: sources/binutils-gdb/gdb/alpha-bsd-nat.c

Source group: `group-000276-6db9cd109c61`
Grouped report: `Docs/researches/groups/group-000276-6db9cd109c61_research.md`

## `sources/binutils-gdb/gdb/alpha-bsd-nat.c`
Purpose: native Alpha BSD target support for register access via `ptrace`, plus BSD kernel-VM PCB support.

Important symbols/configuration:
- `alpha_bsd_nat_target` overrides `fetch_registers` and `store_registers`.
- `getregs_supplies` defines which register numbers come from `PT_GETREGS`.
- `alphabsd_supply_pcb` maps BSD kernel `pcb` state into GDB registers for kvm debugging.

Dependencies/integration:
- Uses `inf-ptrace`, `netbsd-nat`, BSD `ptrace`/`machine/reg.h`, and Alpha helpers from `alpha-bsd-tdep.*`.
- Registers itself via `add_inf_child_target` and adds kernel-VM support with `bsd_kvm_add_target`.

Risks:
- Strong OS ABI dependence: exact `struct reg`, `struct fpreg`, and `struct pcb` layouts must match the target system headers.
- Error handling is immediate `perror_with_name`, so partial register fetch/store is not tolerated.

Study notes:
- This file is mostly transport glue; actual packing/unpacking is delegated to `alpha-bsd-tdep.c`.
- The kvm PCB path is separate from live `ptrace` register access and worth keeping distinct when tracing bugs.
