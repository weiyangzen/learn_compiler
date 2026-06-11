# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/sysreg-sr.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/sysreg-sr.c`
- Purpose: compact save/restore wrappers for non-VHE host/guest sysreg context.
- Important symbols/config: `__sysreg_save_state_nvhe()` saves EL1/common/user/EL2-return state; `__sysreg_restore_state_nvhe()` restores it using saved `MIDR_EL1`/`MPIDR_EL1`.
- Dependencies/integration: called by the run loop in `switch.c`; built on helper families from `hyp/sysreg-sr.h`.
- Risks/study notes: tiny file but ABI-critical because ordering and coverage determine whether host/guest register state leaks across world switches.
