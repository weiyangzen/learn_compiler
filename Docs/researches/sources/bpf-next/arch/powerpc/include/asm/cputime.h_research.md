# Research: sources/bpf-next/arch/powerpc/include/asm/cputime.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/cputime.h`
Purpose: native virtual CPU accounting support using timebase units, with PPC64/PPC32 storage differences and SPLPAR stolen-time reconciliation. It becomes mostly stubbed when native accounting is disabled.
Key symbols/config: `cputime_to_nsecs`, `get_accounting`, `account_cpu_user_entry/exit`, `account_stolen_time`, `CONFIG_VIRT_CPU_ACCOUNTING_NATIVE`, `CONFIG_PPC_SPLPAR`.
Integration/risk/study: The `notrace` entry/exit helpers update unreconciled counters directly and are sensitive to context/ordering. PPC64 PACA-based vs PPC32 thread-info-based storage is the main integration difference.
