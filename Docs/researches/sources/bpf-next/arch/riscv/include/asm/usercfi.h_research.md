# Research: sources/bpf-next/arch/riscv/include/asm/usercfi.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/usercfi.h`
User control-flow-integrity/shadow-stack interface. Under `CONFIG_RISCV_USER_CFI` it defines `cfi_state`, command-line disable modes, allocation/save/restore/lock/status helpers for shadow stack and indirect landing pads, plus global policy queries; stubs otherwise return disabled/`-EINVAL`. Integration role is prctl/task-state/signal/vDSO CFI support; study point is that backward and forward CFI state are tracked separately and partly tied to architectural status bits.
