# Research: sources/bpf-next/arch/s390/include/asm/syscall_wrapper.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/syscall_wrapper.h`
Hooks the generic syscall-definition machinery into s390 register extraction. `SC_S390_REGS_TO_ARGS` maps `orig_gpr2` and `gprs[3..7]`, `SYSCALL_DEFINE0`/`__SYSCALL_DEFINEx` create `__s390x_sys_*` entry points, and the main study note is that the first syscall argument is special-cased through `orig_gpr2`.
