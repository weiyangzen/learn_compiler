# Research: sources/binutils-gdb/bfd/hosts/i386bsd.h

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/hosts/i386bsd.h`
- Purpose: host adaptation for i386 BSD traditional core files.
- Important symbols/configuration: derives `NBPG` from `PAGE_SIZE` if absent; sets `HOST_MACHINE_ARCH=bfd_arch_i386`, `HOST_TEXT_START_ADDR=USRTEXT`; `HOST_STACK_END_ADDR` differs for `__bsdi__` vs other BSDs; failing signal comes from `u.u_sig`; aliases `u_comm` to `u_kproc.kp_proc.p_comm`.
- Dependencies: `<machine/param.h>`, `<machine/vmparam.h>`, BSD `struct user` variants, and `bfd_vma`.
- Integration role: selects correct address-space interpretation across BSD variants without forking the generic core reader.
- Risks: compile-time OS branching hides ABI divergence; non-BSDI path explicitly documents uncertainty for BSD 4.4 compatibility.
- Study notes: the `u_comm` alias shows the backend expects a stable command-field name even when kernel structs differ.
