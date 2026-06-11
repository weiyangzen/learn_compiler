# Research: sources/bpf-next/arch/powerpc/kernel/dawr.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/dawr.c`
- Purpose: DAWR watchpoint register programming and debugfs-based enable control.
- Important symbols: global `dawr_force_enable`, `set_dawr()`, `disable_dawrs_cb()`, `dawr_write_file_bool()`, `dawr_force_setup()`.
- Dependencies: `arch_hw_breakpoint`, `ppc_md.set_dawr` override, direct SPR writes for DAWR0/1, firmware feature detection (`FW_FEATURE_LPAR`), SMP cross-calls, and `arch_debugfs_dir`.
- Integration role: converts generic hardware-breakpoint fields into DAWR/DAWRX bit encodings, with platform override support and POWER9-specific admin opt-in debugfs exposure when DAWR is unsafe by default.
- Risks/study notes: length encoding is in doublewords biased by -1; the debugfs knob is intentionally named dangerous because hypervisor policy may reject writes or system behavior may be unstable.
