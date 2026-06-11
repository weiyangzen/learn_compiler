# Research: sources/bpf-next/arch/nios2/include/asm/irqflags.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/irqflags.h`
Purpose: Nios II local interrupt flag helpers built on control-register access. Key symbols are `arch_local_save_flags()`, `arch_local_irq_restore()`, `arch_local_irq_{disable,enable,save}()`, and `STATUS_PIE`; it depends on `RDCTL/WRCTL` and register bit definitions from `asm/registers.h`. Integration is the arch backend for generic irqflag APIs; risk/study note: restore writes the full `CTL_FSTATUS`, not just the interrupt bit, so callers must pass a previously saved status word.
