# Research: sources/bpf-next/arch/powerpc/kexec/core_32.c

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kexec/core_32.c`
- Purpose: 32-bit default machine_kexec implementation that copies relocation code into the control page and jumps to it.
- Important symbols/config: `default_machine_kexec()` disables IRQs, masks interrupts, copies `relocate_new_kernel` into `image->control_code_page`, flushes icache, optionally runs it directly on some platforms, then calls the relocated function. `machine_kexec_prepare()` is a no-op.
- Integration/risk/study notes: tightly coupled to the relocation blob ABI (`relocate_new_kernel_size`, page list, start address) and platform exclusions like `CONFIG_PPC_85xx`/`CONFIG_44x`. Since this is post-no-return code, allocation and failure paths are intentionally absent.
