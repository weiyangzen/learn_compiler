# Research: sources/bpf-next/arch/riscv/kernel/bugs.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/bugs.c`
- Purpose: tracks and exposes the RISC-V `ghostwrite` vulnerability state, and applies the only visible mitigation here by disabling the T-Head vector vendor extension before alternatives patching.
- Important symbols: `ghostwrite_state`, `ghostwrite_set_vulnerable()`, `ghostwrite_enable_mitigation()`, `ghostwrite_get_state()`, `cpu_show_ghostwrite()`.
- Dependencies: `CONFIG_RISCV_ISA_XTHEADVECTOR`, `cpu_mitigations_off()`, `disable_xtheadvector()`, sysfs CPU vulnerability reporting via `cpu_show_*`.
- Integration role: `cpufeature.c` calls `ghostwrite_enable_mitigation()` immediately after extension detection so later alternative patch decisions see the mitigated state.
- Risks: mitigation is timing-sensitive; comments say it must run after extension probing but before boot-time alternative patching. If called too late, alternatives may already assume `xtheadvector` is usable.
- Study notes: state defaults to zero-valued `UNAFFECTED`; output collapses unknown states to `Vulnerable`.
