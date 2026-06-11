# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/32/kup-8xx.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/kup-8xx.h`
- Purpose: KUAP/KUEP-style access protection control for 8xx via `MD_AP`.
- Important symbols/config: save/lock/restore helpers around `regs->kuap`, `uaccess_begin_8xx/end_8xx`, `allow_user_access`, `prevent_user_access[_return]`, and debug assertion helper under `CONFIG_PPC_KUAP_DEBUG`.
- Dependencies/integration: relies on SPR accessors, MMU feature patching macros, and exception `pt_regs` state. It integrates with entry/exit code and uaccess hardening.
- Risks/study notes: restore helper ignores its `kuap` argument and writes `regs->kuap`, so the saved-register contract matters; fault classification is bit-pattern-based and 8xx-specific.
