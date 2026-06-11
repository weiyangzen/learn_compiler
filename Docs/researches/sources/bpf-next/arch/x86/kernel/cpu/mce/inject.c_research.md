# Research: sources/bpf-next/arch/x86/kernel/cpu/mce/inject.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mce/inject.c`
- Purpose: debug/testing injector for synthetic machine-check records, supporting software decode-only injection and hardware/APIC-triggered injection paths.
- Important symbols: global `i_mce`, `inj_type`, `raise_mce()`, `do_inject()`, `prepare_msrs()`, debugfs files (`status`, `misc`, `addr`, `synd`, `ipid`, `bank`, `flags`, `cpu`, `README`), notifier `inject_nb`, and NMI hook `mce_raise_notify()`.
- Dependencies/config: built by `CONFIG_X86_MCE_INJECT`; uses debugfs, notifier chain from `dev-mcelog`, APIC/NMI/IPI helpers, SMCA/MSR access, and AMD northbridge config for special bank-4 routing.
- Integration role: user writes debugfs knobs to define an MCE payload; writing `bank` validates the target and triggers injection through software logging, #MC, deferred interrupt, or threshold interrupt.
- Risks/study notes: hardware injection is platform-dependent and explicitly probed via `check_hw_inj_possible()`; some paths can panic the machine; state is shared in global `i_mce`, so injection is serialized with `mce_inject_mutex`.
